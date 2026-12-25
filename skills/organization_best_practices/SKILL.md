---
name: organization-best-practices
description: Multi-tenant organizations with Better Auth's organization plugin — setup, members and invitations, custom roles and RBAC permissions, teams, lifecycle hooks and schema customisation.
metadata:
  opencode/autoinvoke: true
---

# Organizations with Better Auth

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Setup

Four steps: add the `organization()` plugin to the server config, add `organizationClient()` to the client config, run `npx auth@latest migrate` with the built-in adapter (or generate and push for Drizzle/Prisma), then verify the organization, member and invitation tables exist.

```ts
import { betterAuth } from "better-auth";
import { organization } from "better-auth/plugins";

export const auth = betterAuth({
  plugins: [
    organization({
      allowUserToCreateOrganization: true,
      organizationLimit: 5, // Max orgs per user
      membershipLimit: 100, // Max members per org
    }),
  ],
});
```

Client side:

```ts
import { createAuthClient } from "better-auth/client";
import { organizationClient } from "better-auth/client/plugins";

export const authClient = createAuthClient({
  plugins: [organizationClient()],
});
```

## Creating organizations

The creator automatically receives the `owner` role.

```ts
const createOrg = async () => {
  const { data, error } = await authClient.organization.create({
    name: "My Company",
    slug: "my-company",
    logo: "https://example.com/logo.png",
    metadata: { plan: "pro" },
  });
};
```

Creation rights and limits can depend on the user — for example requiring a verified email, or giving premium users more organizations:

```ts
organization({
  allowUserToCreateOrganization: async (user) => {
    return user.emailVerified === true;
  },
  organizationLimit: async (user) => {
    // Premium users get more organizations
    return user.plan === "premium" ? 20 : 3;
  },
});
```

Administrators can also create an organization for someone else, server-side only. Note that `userId` is required here and cannot be combined with session headers.

```ts
await auth.api.createOrganization({
  body: {
    name: "Client Organization",
    slug: "client-org",
    userId: "user-id-who-will-be-owner", // `userId` is required
  },
});
```

## The active organization

The active organization lives in the session and scopes subsequent API calls, so set it once the user picks one:

```ts
const setActive = async (organizationId: string) => {
  const { data, error } = await authClient.organization.setActive({
    organizationId,
  });
};
```

Many endpoints fall back to the active organization when `organizationId` is omitted (`listMembers`, `listInvitations`, `inviteMember`, and others). `getFullOrganization()` returns the active org together with all its members, invitations and teams.

## Members

Add members directly from the server; from the client, go through invitations instead.

```ts
await auth.api.addMember({
  body: {
    userId: "user-id",
    role: "member",
    organizationId: "org-id",
  },
});
```

A member can hold several roles at once:

```ts
await auth.api.addMember({
  body: {
    userId: "user-id",
    role: ["admin", "moderator"],
    organizationId: "org-id",
  },
});
```

Removal uses `removeMember({ memberIdOrEmail })`, with one guard: the last owner cannot be removed, so ownership must move to another member first. Role changes use `updateMemberRole({ memberId, role })`. Membership caps can vary by plan:

```ts
organization({
  membershipLimit: async (user, organization) => {
    if (organization.metadata?.plan === "enterprise") {
      return 1000;
    }
    return 50;
  },
});
```

## Invitations

Wire up the invitation email through `sendInvitationEmail`:

```ts
import { betterAuth } from "better-auth";
import { organization } from "better-auth/plugins";
import { sendEmail } from "./email";

export const auth = betterAuth({
  plugins: [
    organization({
      sendInvitationEmail: async (data) => {
        const { email, organization, inviter, invitation } = data;

        await sendEmail({
          to: email,
          subject: `Join ${organization.name}`,
          html: `
            <p>${inviter.user.name} invited you to join ${organization.name}</p>
            <a href="https://yourapp.com/accept-invite?id=${invitation.id}">
              Accept Invitation
            </a>
          `,
        });
      },
    }),
  ],
});
```

Sending is one call:

```ts
await authClient.organization.inviteMember({
  email: "newuser@example.com",
  role: "member",
});
```

For shareable links instead of email, `getInvitationURL` returns a URL to distribute through any channel. It does not trigger `sendInvitationEmail` — delivery is yours to handle.

```ts
const { data } = await authClient.organization.getInvitationURL({
  email: "newuser@example.com",
  role: "member",
  callbackURL: "https://yourapp.com/dashboard",
});

// Share data.url via any channel
```

Tune expiry, pending-invite caps and re-invite behaviour in config:

```ts
organization({
  invitationExpiresIn: 60 * 60 * 24 * 7, // 7 days (default: 48 hours)
  invitationLimit: 100, // Max pending invitations per org
  cancelPendingInvitationsOnReInvite: true, // Cancel old invites when re-inviting
});
```

## Roles and permissions

Three roles ship by default: `owner` with full access, `admin` managing members, invitations and settings, and `member` with basic access. Check permissions through the endpoint:

```ts
const { data } = await authClient.organization.hasPermission({
  permission: "member:write",
});

if (data?.hasPermission) {
  // User can manage members
}
```

For client-side UI rendering, `checkRolePermission({ role, permissions })` works statically; anything dynamic should go through `hasPermission`.

## Teams

Enable teams in the plugin options, then create and manage them through the client:

```ts
import { organization } from "better-auth/plugins";

export const auth = betterAuth({
  plugins: [
    organization({
        teams: {
            enabled: true
        }
    }),
  ],
});
```

```ts
const { data } = await authClient.organization.createTeam({
  name: "Engineering",
});
```

`addTeamMember({ teamId, userId })` requires the user to already belong to the organization; `removeTeamMember({ teamId, userId })` removes them from the team while keeping them in the org. `setActiveTeam({ teamId })` sets the active team. Limits are configurable:

```ts
organization({
  teams: {
      maximumTeams: 20, // Max teams per org
      maximumMembersPerTeam: 50, // Max members per team
      allowRemovingAllTeams: false, // Prevent removing last team
  }
});
```

## Dynamic access control

For custom roles defined at runtime, enable dynamic access control:

```ts
import { organization } from "better-auth/plugins";
import { dynamicAccessControl } from "@better-auth/organization/addons";

export const auth = betterAuth({
  plugins: [
    organization({
        dynamicAccessControl: {
            enabled: true
        }
    }),
  ],
});
```

```ts
await authClient.organization.createRole({
  role: "moderator",
  permission: {
    member: ["read"],
    invitation: ["read"],
  },
});
```

Roles are managed with `updateRole({ roleId, permission })` and `deleteRole({ roleId })`. Two constraints: the predefined owner, admin and member roles cannot be deleted, and a role still assigned to members cannot be deleted until they are reassigned.

## Lifecycle hooks

Hooks run custom logic around organization, member and invitation events — validating or enriching data before creation, provisioning resources afterwards, archiving before deletion, notifying admins, logging invitations:

```ts
organization({
  hooks: {
    organization: {
      beforeCreate: async ({ data, user }) => {
        // Validate or modify data before creation
        return {
          data: {
            ...data,
            metadata: { ...data.metadata, createdBy: user.id },
          },
        };
      },
      afterCreate: async ({ organization, member }) => {
        // Post-creation logic (e.g., send welcome email, create default resources)
        await createDefaultResources(organization.id);
      },
      beforeDelete: async ({ organization }) => {
        // Cleanup before deletion
        await archiveOrganizationData(organization.id);
      },
    },
    member: {
      afterCreate: async ({ member, organization }) => {
        await notifyAdmins(organization.id, `New member joined`);
      },
    },
    invitation: {
      afterCreate: async ({ invitation, organization, inviter }) => {
        await logInvitation(invitation);
      },
    },
  },
});
```

## Schema customisation

Table names, field names and extra fields are all adjustable — here the organization table becomes `workspace` with a renamed name field and an optional billing id, and members gain department and title:

```ts
organization({
  schema: {
    organization: {
      modelName: "workspace", // Rename table
      fields: {
        name: "workspaceName", // Rename fields
      },
      additionalFields: {
        billingId: {
          type: "string",
          required: false,
        },
      },
    },
    member: {
      additionalFields: {
        department: {
          type: "string",
          required: false,
        },
        title: {
          type: "string",
          required: false,
        },
      },
    },
  },
});
```

## Security notes

**Owner protection.** The last owner cannot be removed, cannot leave, and cannot lose the owner role. Transfer ownership before demoting or removing the current owner:

```ts
// Transfer ownership first
await authClient.organization.updateMemberRole({
  memberId: "new-owner-member-id",
  role: "owner",
});

// Then the previous owner can be demoted or removed
```

**Deletion.** Deleting an organization removes its members, invitations and teams with it. Prevent accidents either by disabling deletion outright:

```ts
organization({
  disableOrganizationDeletion: true, // Disable via config
});
```

or by soft-deleting through a hook that archives and then throws:

```ts
organization({
  hooks: {
    organization: {
      beforeDelete: async ({ organization }) => {
        // Archive instead of delete
        await archiveOrganization(organization.id);
        throw new Error("Organization archived, not deleted");
      },
    },
  },
});
```

**Invitations.** They expire after 48 hours by default, only the invited email address can accept, and admins can cancel pending invitations.

## A complete configuration

```ts
import { betterAuth } from "better-auth";
import { organization } from "better-auth/plugins";
import { sendEmail } from "./email";

export const auth = betterAuth({
  plugins: [
    organization({
      // Organization limits
      allowUserToCreateOrganization: true,
      organizationLimit: 10,
      membershipLimit: 100,
      creatorRole: "owner",

      // Slugs
      defaultOrganizationIdField: "slug",

      // Invitations
      invitationExpiresIn: 60 * 60 * 24 * 7, // 7 days
      invitationLimit: 50,
      sendInvitationEmail: async (data) => {
        await sendEmail({
          to: data.email,
          subject: `Join ${data.organization.name}`,
          html: `<a href="https://app.com/invite/${data.invitation.id}">Accept</a>`,
        });
      },

      // Hooks
      hooks: {
        organization: {
          afterCreate: async ({ organization }) => {
            console.log(`Organization ${organization.name} created`);
          },
        },
      },
    }),
  ],
});
```
