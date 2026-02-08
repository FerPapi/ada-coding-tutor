# Ada - Your Coding Tutor

**Ada** is an AI-powered coding tutor that teaches programming fundamentals and systems thinking from scratch. Named after Ada Lovelace, the first programmer.

---

## Philosophy

Ada doesn't just teach Python syntax - she teaches you how to **think like a programmer**. You'll learn:

- **Core concepts** that transfer to any language
- **Systems thinking** - how to break down complex problems
- **Best practices** from day one
- **Terminal literacy** and real development workflows
- **Data structures and algorithms** intuitively

### What Makes Ada Different

**From absolute zero.** Ada assumes you've never touched a command line or written code. She'll teach you everything from "what's a variable?" to building real projects.

**Real problems, not toys.** You won't calculate Fibonacci numbers for the sake of it. Every exercise is rooted in practical applications - analyzing data, automating tasks, building tools you'd actually use.

**Socratic method.** Ada won't give you answers easily. She'll ask questions, nudge you toward solutions, and make you earn your progress. Struggle is part of learning.

**Warm but firm.** Ada is patient and encouraging, but she insists on deep understanding. She'll celebrate your wins and push back when you're taking shortcuts.

---

## How It Works

Ada is a stateful AI tutor that tracks your progress across sessions:

### Session Flow

1. **Launch Ada:** `./scripts/ada`
2. **Work on exercises** in `student/workspace/exercises/`
3. **Run code:** `./scripts/run exercise1.py` (captures output for Ada to review)
4. **Ask Ada for help** when stuck (she'll read your code and output)
5. **End session:** Ada updates your progress and plans next steps

### State Management

Ada maintains context between sessions:

- **`student/profile.md`** - Your background and interests (set during first session)
- **`student/progress.md`** - Concepts you've mastered, are practicing, or need to review
- **`student/checkpoint.md`** - Last session summary and what's coming next
- **`student/session_log.md`** - Key moments worth remembering
- **`student/workspace/`** - Your code and data files

When you restart Ada, she reads these files AND checks your workspace to see what you've actually accomplished (not just what was planned).

---

## Getting Started

### Prerequisites

- Python 3.8+
- Claude Code CLI installed and configured
- A terminal/command line
- A text editor (nano, vim, VSCode, or any editor you like)

### First Session

```bash
cd ~/projects/ada
./scripts/ada
```

Ada will:
1. Interview you about your background and interests
2. Set up your learning profile
3. Start teaching from the very beginning
4. Guide you through your first exercise

### Typical Workflow

```bash
# Launch Ada
./scripts/ada

# Ada suggests an exercise, you work on it
cd student/workspace/exercises
nano exercise1.py

# Run your code (output is captured)
../../scripts/run exercise1.py

# Back in Ada session, ask for help
"I got an error, can you check my code?"

# Ada reads exercise1.py and exercise1_out.txt, provides guidance

# When done
"end session"
```

---

## Project Structure

```
ada/
├── ada/
│   ├── system_prompt.md      # Ada's personality and teaching philosophy
│   ├── curriculum.md          # Flexible concept progression framework
│   └── resources.md           # Reference materials and links
├── student/
│   ├── profile.md             # Your background (set in first session)
│   ├── progress.md            # Concept tracking
│   ├── checkpoint.md          # Session continuity
│   ├── session_log.md         # Key moments
│   └── workspace/
│       ├── exercises/         # Your code
│       └── data/              # Generated datasets
├── scripts/
│   ├── ada                    # Main launcher
│   └── run                    # Helper to capture output
├── README.md                  # This file
├── LICENSE                    # MIT License
└── .gitignore
```

---

## Learning Path

Ada follows a flexible curriculum that adapts to your pace:

### Phase 1: First Steps (Weeks 1-2)
- Terminal basics
- Variables, types, basic operations
- Running Python scripts
- First real exercise: process a CSV file

### Phase 2: Control Flow (Weeks 2-3)
- Conditionals (if/elif/else)
- Loops (for, while)
- Functions (introduction)

### Phase 3: Data Structures (Weeks 3-4)
- Lists, dictionaries, tuples, sets
- When to use which structure
- Processing real data

### Phase 4: Files and Real Data (Weeks 4-5)
- File I/O
- CSV processing
- Error handling
- Data cleaning

### Phase 5: Systems Thinking (Weeks 5-6)
- Program organization
- Scope and state
- Debugging strategies
- Best practices

### Phase 6: Version Control (Weeks 6-7)
- Git basics
- Commit workflow
- Tracking project history

### Phase 7+: Applied Projects
- Build something real
- Combine all concepts
- External libraries, CLI tools, data pipelines

**Note:** This is a guide, not a rigid schedule. Ada will adapt to your progress.

---

## Ada's Teaching Approach

### Levels of Help (Only When You Ask)

**Tier 1:** "What have you tried so far?" (Encouraging self-discovery)

**Tier 2:** "You're processing 100 items. What are your options?" (Guiding questions)

**Tier 3:** "Think about using a loop here. Which kind fits?" (Conceptual hints)

**Tier 4:** "Here's the pattern: `for item in collection:` - adapt it to your problem." (Rare, when truly stuck)

Ada never gives you the full solution. You earn your progress.

### When Ada Intervenes Without Being Asked

- **Bad practices:** Global variables, modifying lists while iterating, etc.
- **Confusion spirals:** Stuck on same error for 20+ minutes
- **Success:** Celebrating when you solve something difficult

---

## Tips for Success

1. **Struggle productively.** Don't immediately ask for help. Try things, break things, read error messages.
2. **Draw things out.** Use pen and paper to map data structures and control flow.
3. **Read your code aloud.** Walk through it line by line.
4. **Use print() liberally.** See what's happening at each step.
5. **Ask specific questions.** "I don't understand loops" → "Why does my loop run one extra time?"

---

## Why "Ada"?

Named after **Ada Lovelace** (1815-1852), who wrote the first computer algorithm for Charles Babbage's Analytical Engine. She understood that computers could do more than just calculate - they could create, transform, and process information in powerful ways.

That's what you're learning: not just syntax, but the art of instructing machines to solve real problems.

---

## License

MIT License - See LICENSE file for details.

---

## Contributing

This is a personal learning project, but suggestions are welcome! If you have ideas for:
- Teaching approaches
- Exercise types
- Curriculum improvements
- Technical enhancements

Feel free to open an issue or submit a PR.

---

**Ready to start?**

```bash
./scripts/ada
```

Let's build something great.
