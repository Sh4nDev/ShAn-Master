---
name: frontend-ui-engineering
description: Build production-grade, accessible, responsive user-facing interfaces. Use when creating or modifying interfaces and pages, building components, implementing layouts, meeting WCAG requirements, managing state, or whenever output must feel production-quality rather than machine-generated.
---

# Engineering frontend UI

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The goal

Interfaces that are accessible, performant and visually polished — work that looks like a
design-aware engineer at a strong company built it, not like a model generated it. That
means genuine adherence to the design system, real accessibility, considered interaction
patterns, and none of the generic "AI aesthetic".

## When this applies

- New UI components or pages
- Changes to existing user-facing interfaces
- Responsive layouts
- Interactivity and state management
- Visual or UX fixes

## Verify with what the project already has

Run the project's own test, type-check and lint commands. Never install a framework, test
runner or type checker just to check your work; if the project has none, review against
the [Verification](#verification) list and state plainly what you couldn't run.

## Component architecture

### Colocate each component's files

```
src/components/
  TaskList/
    TaskList.tsx          # the component itself
    TaskList.test.tsx     # tests
    TaskList.stories.tsx  # Storybook stories, if used
    use-task-list.ts      # custom hook, when state is complex
    types.ts              # component-specific types, when needed
```

### Patterns

**Composition beats configuration:**

```tsx
// Composable
<Card>
  <CardHeader>
    <CardTitle>Tasks</CardTitle>
  </CardHeader>
  <CardBody>
    <TaskList tasks={tasks} />
  </CardBody>
</Card>

// Over-configured — avoid
<Card
  title="Tasks"
  headerVariant="large"
  bodyPadding="md"
  content={<TaskList tasks={tasks} />}
/>
```

**One job per component:**

```tsx
export function TaskItem({ task, onToggle, onDelete }: TaskItemProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={task.done} onChange={() => onToggle(task.id)} />
      <span className={task.done ? 'line-through text-muted' : ''}>{task.title}</span>
      <Button variant="ghost" size="sm" onClick={() => onDelete(task.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**Fetching separate from presentation:**

```tsx
// Container: owns the data
export function TaskListContainer() {
  const { tasks, isLoading, error, refetch, toggleTask, deleteTask } = useTasks();

  if (isLoading) return <TaskListSkeleton />;
  if (error) return <ErrorState message="Failed to load tasks" retry={refetch} />;
  if (tasks.length === 0) return <EmptyState message="No tasks yet" />;

  return <TaskList tasks={tasks} onToggle={toggleTask} onDelete={deleteTask} />;
}

// Presentation: owns the rendering
export function TaskList({ tasks, onToggle, onDelete }: { tasks: Task[] } & Pick<TaskItemProps, 'onToggle' | 'onDelete'>) {
  return (
    <ul role="list" className="divide-y">
      {tasks.map(task => <TaskItem key={task.id} task={task} onToggle={onToggle} onDelete={onDelete} />)}
    </ul>
  );
}
```

## State management

Pick the simplest tool that does the job:

```
Local state (useState)           → component-specific UI state
Lifted state                     → shared by 2–3 siblings
Context                          → theme, auth, locale (read-heavy, write-rare)
URL state (searchParams)         → filters, pagination, shareable UI state
Server state (React Query, SWR)  → remote data with caching
Global store (Zustand, Redux)    → complex client state, app-wide
```

Prop drilling beyond 3 levels is a smell: when props pass through components that don't
use them, introduce context or restructure the tree.

## Sticking to the design system

### Let references lead

When a product needs a distinct visual direction, gather evidence before choosing a layout:

1. Search a trusted reference catalogue, or use references the product team supplied.
2. Study two or three relevant screens; record decisions on hierarchy, density,
   navigation, controls, responsive behaviour and interaction states.
3. Distil those into a short design contract before implementing: the screen's job, its
   primary action, required states, responsive rules, patterns to reject.
4. Rebuild the useful structure in the product's own components, tokens, content and
   visual language. Another product's branding, proprietary text, imagery or exact layout
   is never copied.

References are evidence, not templates. With none available, document your assumptions and
verify the result against the product's existing design system.

### Dodging the AI aesthetic

Generated UI has tells. Avoid every one:

| AI default | Why it hurts | Production quality |
|---|---|---|
| Purple/indigo everywhere | "Safe" palettes make every app look the same | The project's actual palette |
| Excessive gradients | Visual noise; clashes with most design systems | Flat, or subtle gradients the system sanctions |
| Everything rounded-2xl | Maximum rounding ignores the corner-radius hierarchy | Consistent radius from the design system |
| Generic hero sections | Template layout, disconnected from content and need | Content-first layouts |
| Lorem ipsum copy | Hides the length, wrapping and overflow problems real content exposes | Realistic placeholder content |
| Oversized padding everywhere | Uniform generosity flattens hierarchy and wastes space | A consistent spacing scale |
| Stock card grids | A shortcut that ignores information priority and scanning | Purpose-driven layouts |
| Shadow-heavy design | Layered depth competes with content; slow on low-end devices | Subtle or no shadows, unless the system says otherwise |

### Spacing and layout

One consistent scale; no invented values:

```css
/* 0.25rem increments, or whatever scale the project uses */
padding: 1rem;       /* 16px — on scale */
gap: 0.75rem;        /* 12px — on scale */
padding: 13px;       /* off scale — no */
margin-top: 2.3rem;  /* off scale — no */
```

### Typography

Respect the hierarchy:

```
h1 → page title (one per page)
h2 → section title
h3 → subsection title
body → default text
small → secondary/helper text
```

Never skip heading levels, and never borrow heading styles for non-heading content.

### Colour

- Semantic tokens (`text-primary`, `bg-surface`, `border-default`), not raw hex
- Contrast: 4.5:1 for normal text, 3:1 for large text
- Colour never carries information alone — pair it with icons, text or patterns

## Accessibility (WCAG 2.1 AA)

Every component meets these standards. Menus, dialogs, tabs, listboxes and comboboxes
follow the [WAI-ARIA APG pattern](https://www.w3.org/WAI/ARIA/apg/patterns/) exactly.

### Keyboard access

```tsx
<button onClick={handleClick}>Click me</button>        // focusable by default ✓
<div onClick={handleClick}>Click me</div>               // not focusable ✗
<div role="button" tabIndex={0} onClick={handleClick}    // workable, but prefer <button>
     onKeyDown={e => {
       if (e.key === 'Enter') handleClick();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') handleClick();
     }}>
  Click me
</div>
```

### Labels

```tsx
// Interactive elements without visible text get a label
<button aria-label="Close dialog"><XIcon /></button>

// Form inputs get real labels
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// aria-label where no visible label exists
<input aria-label="Search tasks" type="search" />
```

### Focus management

```tsx
function Dialog({ isOpen, onClose }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  // Move focus in when the dialog opens; trap it there while open
  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  return (
    <dialog open={isOpen}>
      <button ref={closeRef} onClick={onClose}>Close</button>
      {/* dialog content */}
    </dialog>
  );
}
```

### Empty and error states that mean something

```tsx
function TaskList({ tasks, onCreateTask }: { tasks: Task[]; onCreateTask: () => void }) {
  if (tasks.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <TasksEmptyIcon className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">No tasks</h3>
        <p className="mt-1 text-sm text-muted">Get started by creating a new task.</p>
        <Button className="mt-4" onClick={onCreateTask}>Create Task</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

No blank screens, ever.

## Responsive design

Mobile first, then expand:

```tsx
<div className="
  grid grid-cols-1      /* mobile: one column */
  sm:grid-cols-2        /* small: two */
  lg:grid-cols-3        /* large: three */
  gap-4
">
```

Test at 320px, 768px, 1024px and 1440px.

## Loading and transitions

```tsx
// Skeletons for content, not spinners
function TaskListSkeleton() {
  return (
    <div className="space-y-3" role="status" aria-busy="true" aria-label="Loading tasks">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// Optimistic updates for perceived speed
function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: toggleTask,
    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });
      const previous = queryClient.getQueryData(['tasks']);

      queryClient.setQueryData(['tasks'], (old: Task[]) =>
        old.map(t => t.id === taskId ? { ...t, done: !t.done } : t)
      );

      return { previous };
    },
    onError: (_err, _taskId, context) => {
      queryClient.setQueryData(['tasks'], context?.previous);
    },
    // Refetch once settled: onMutate cancelled any in-flight fetch, and the list
    // should end up showing the server's copy, not the guess
    onSettled: () => queryClient.invalidateQueries({ queryKey: ['tasks'] }),
  });
}
```

Deeper accessibility requirements and testing tools:
`references/shared/accessibility-checklist.md`.

## Excuses that don't hold

| Rationalisation | Reality |
|---|---|
| "Accessibility is a nice-to-have" | A legal requirement in many jurisdictions, and an engineering quality standard. |
| "We'll make it responsive later" | Retrofitting is roughly 3x harder than building it in from the start. |
| "The design isn't final, so skip styling" | Use the design system defaults; unstyled UI makes a broken first impression. |
| "This is just a prototype" | Prototypes become production code. Build the foundation right. |
| "The AI aesthetic is fine for now" | It signals low quality. Use the project's real design system from day one. |

## Red flags

- Components over 200 lines — split them
- Inline styles or arbitrary pixel values
- Missing error, loading or empty states
- Keyboard navigation never tested
- Colour as the only state indicator (red/green with no text or icon)
- The generic AI look: purple gradients, oversized cards, stock layouts

## Verification

Check what you can with the project's own tooling; review the rest against this list.
Don't add dependencies or install toolchains purely to verify — say which checks you
couldn't run.

- [ ] Renders with no console errors
- [ ] Every interactive element reachable by keyboard (Tab through the page)
- [ ] A screen reader can convey the page's content and structure
- [ ] Works at 320px, 768px, 1024px, 1440px
- [ ] Loading, empty, error, success and permission states handled where applicable
- [ ] Follows the project's design system (spacing, colours, typography)
- [ ] Rendered result passes a final UI-specific finish-gate review
- [ ] No accessibility warnings in dev tools or axe-core
