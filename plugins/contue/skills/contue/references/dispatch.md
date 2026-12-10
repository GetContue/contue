# Dispatch and handoff (the issue is the handoff)

- Before dispatching, write the conclusions just settled with the user onto the issue. Do not pre-write on the issue who does what. Do not send two agents that change files into the same directory at the same time.
- The dispatch message gives the issue number, the part of the issue to do, the role (execute, review, or take over), and the working directory. Do not retell the issue. Tell the agent:
  - Every role: read the issue before acting, record on it at key points, and do not dispatch further.
  - Review: check against the requirement and the user's own words for anything missed; verify only, do not change.
  - Take over: first check the actual changes in the working tree against the issue, then continue.
- Run it in the background. While it runs, do not read its process output. When it ends normally, read the issue; when it exits abnormally, read the error. No output or a timeout does not mean it has exited; until you confirm it has, do not send another agent to do the same thing. For rework, continue the original session when you can.
- If execution, review, a fix, and a second review still do not pass, finish it yourself; if the cause is an ambiguous requirement, ask the user first. Do not send a third round.
