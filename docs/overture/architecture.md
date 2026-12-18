# Repository Structure

```
overture/
├── .claude-plugin/
│   └── marketplace.json        # Manages all plugins
│
├── agents/                     # Shared agents (symlinked by all plugins)
│   ├── code-reviewer.md
│   ├── expert-analyst.md       # Multi-expert analysis
│   ├── cleanup-executor.md     # Safe code removal
│   ├── investigator.md         # Diagnosis workflow
│   ├── verifier.md             # Diagnosis workflow
│   ├── solver.md               # Diagnosis workflow
│   ├── scope-discoverer.md     # Reverse engineering workflow
│   ├── code-verifier.md        # Reverse engineering workflow
│   ├── ux-designer.md          # UX/UI design (frontend)
│   ├── task-executor.md
│   ├── technical-designer.md
│   └── ...
│
├── commands/                   # Shared commands
│   ├── implement.md
│   ├── design.md
│   ├── audit.md                # Dead code audit
│   ├── diagnose.md             # Problem diagnosis
│   ├── reverse-engineer.md     # Reverse documentation
│   ├── setup-context.md        # Project context initialization
│   ├── brand-context.md        # Brand system initialization
│   ├── code-context.md         # Code system initialization
│   ├── create-plan.md
│   ├── build.md
│   └── ...
│
├── skills/                     # Skills (auto-loaded by agents)
│   ├── ai-development-guide/
│   ├── coding-principles/
│   ├── testing-principles/
│   ├── expert-analysis-guide/  # Multi-expert analysis framework
│   ├── implementation-approach/
│   ├── project-context/        # Project-specific context
│   ├── technical-spec/         # Technical design rules
│   ├── design-system/          # Design system: designing and implementing it
│   ├── typescript-rules/       # Frontend-specific
│   └── ...
│
├── backend/                    # backend-overture plugin
│   ├── agents/                 # Symlinks to shared agents
│   ├── commands/               # Symlinks to shared commands
│   ├── skills/                 # Symlinks to shared skills
│   └── .claude-plugin/
│       └── plugin.json
│
├── frontend/                   # frontend-overture plugin
│   ├── agents/                 # Symlinks to shared agents
│   ├── commands/               # Symlinks to shared commands
│   ├── skills/                 # Symlinks to shared skills
│   └── .claude-plugin/
│       └── plugin.json
│
├── fullstack/                  # fullstack-overture plugin
│   ├── agents/                 # Symlinks to shared agents
│   ├── commands/               # Symlinks to shared commands
│   ├── skills/                 # Symlinks to shared skills
│   └── .claude-plugin/
│       └── plugin.json
│
├── gamedev/                    # gamedev-overture plugin
│   ├── agents/                 # Symlinks + local gamedev agents
│   │   ├── sr-game-designer.md       # GDD creation, vision ownership
│   │   ├── mid-game-designer.md      # Feature specs, balancing
│   │   ├── mechanics-developer.md    # External game mechanics analysis
│   │   ├── data-scientist.md         # External game retention analysis
│   │   ├── game-feel-developer.md    # External game feel analysis
│   │   ├── market-analyst.md         # Market analysis, Go/No-Go
│   │   ├── producer-agent.md         # Project management, timeline
│   │   ├── sr-game-artist.md         # Art direction, style guide
│   │   ├── technical-artist.md       # Pipeline, atlases, shaders
│   │   ├── game-ui-designer.md            # HUD, menus, accessibility
│   │   ├── qa-agent.md               # Tests against the documents
│   │   ├── gamedev-work-planner.md   # Work plan, phases by stage
│   │   └── ... (shared symlinks)
│   ├── commands/               # Symlinks + local implement.md, game-analyze.md
│   ├── skills/                 # Symlinks + local skills
│   │   ├── workflow-gamedev/  # Gamedev flows
│   │   └── documentation-criteria/           # Extended with game templates
│   └── .claude-plugin/
│       └── plugin.json
│
├── LICENSE
└── README.md
```
