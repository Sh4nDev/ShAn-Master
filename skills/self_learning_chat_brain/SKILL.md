# Self Learning Chat Brain

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — original skill for shan-master, plain markdown, no scripts run.

## Name the method honestly before building

- This skill applies when the user asks for a chat feature that learns from conversation, a teachable assistant brain, or their own model without an external AI API.
- Before building, separate a trained model from a teachable answer store in plain words. A store with matching and auto-learning answers from taught pairs and near matches; a trained model generalises from training data and needs data preparation, compute, and evaluation that a normal web deployment does not provide.
- When the user asks how a model is taught, explain the training data shape with one concrete example in the format the chosen route expects — such as one instruction-and-output pair per line — and state that uploading data alone trains nothing.
- Names, spelling, and route names are confirmed character for character before building. A spoken model name can arrive transcribed two ways, and the route, page labels, and client contract must all carry the spelling the user approved.

## Designing how it learns from normal conversation

- Inventory first: the existing chat routes, data store, and matching behaviour, before any learning is added. Record how replies are chosen today, what an unknown question triggers, and which odd behaviours are intentional rather than bugs — asking the user before calling an odd display a fault.
- The user chooses the learning gate, and exactly that choice gets built. An approval gate holds unknown questions for review before saving; auto-learn saves from normal conversation with no approval step. Switching between them is a superseding instruction that removes the old flow rather than leaving both wired in.
- Auto-learn is designed as an explicit state machine: an unknown question is remembered for that user and session for a short expiry; the next normal message is saved as its answer; direct teach patterns save at once; a new topic, a command, or an expired pending question never becomes an answer by accident.
- Near questions match without answers being invented. Normalise case, punctuation, and the script variants the user actually types — native script and romanised forms of the same language, for instance — set a match threshold, and below that threshold ask, or admit unknown, rather than returning the nearest wrong answer.
- Even with no approval step chosen, guard what auto-learn may save: secrets, credentials, and one-time codes are never learned; learned pairs are scoped to the user or session that taught them; edit and delete exist so a bad lesson can be removed.
- The visible surface stays exactly as the user directs. Where the website must remain a plain talking page with nothing said about the brain inside it, labels are renamed to match that direction, and it is verified that no brain wording, pending list, or training language reaches the page.

## Ownership split and the client contract

- Who builds the brain and who builds each client is named before work starts: one owner for the learning core and answer store, and each app or page owner builds only its talking part against the contract, so no second local brain grows beside the shared one.
- The whole client contract is published with the brain: endpoint, method, parameters, example request and response, unknown-question behaviour, error shape, cross-origin rules, and where the user sets any secret value themselves — the secret value itself never appears in chat, code, or documentation.
- Commands and conversation stay separate in the client. Local device commands run locally under their own confirmation rules; only non-command chat or voice text goes to the brain, with the reply shown and spoken by the client.

## Verifying learning without polluting it

- The live route is tested with ordinary conversation under a disposable test identity: a known answer, a near match in each script the user types, an unknown question, the auto-learned answer on the next message, the same question asked again, and expiry or topic change not saving a wrong pair.
- What is verified and what is not is reported in evidence terms. A route returning an auth error without its secret proves the gate, not the learning; a signed-in page check the user still owes stays listed as pending rather than claimed done.
- The growth limit is stated plainly: more taught pairs widen coverage, but matching does not become reasoning. Name what real training data, compute, and evaluation would be needed before promising a model that analyses new questions on its own.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading the site repository and pushing the approved brain route change.
- `muse.connector_search` finds other connectors; `muse.skill_search` finds related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Where the user wants learning now, start with the teachable store and clean taught pairs, keeping the pairs exportable so the same data can later feed real fine-tuning.
- Keep a review list as an internal log even under auto-learn, so wrong pairs can be found and deleted without putting an approval step back into conversation.
