# Jebrody! 🎬

A fully-featured Jeopardy-style trivia game for game nights, parties, and classrooms. Single HTML file, no server required.

## Features

- **CSV-driven questions** — Create your own game with a simple spreadsheet
- **Multiple rounds** — Support for Round 1, Double Jeopardy (Round 2), Final Jeopardy, and Tiebreakers
- **Daily Doubles** — Configurable number per round with risk-based wagering
- **Rich formatting** — Markdown support with headers, bold, italic, lists, colors, and images
- **Customizable timers** — Per-round timer toggles (Round 1, Round 2, Daily Doubles)
- **House Rules** — Editable in-game rules overlay
- **Score management** — Click player scores and use ↑/↓ arrow keys to adjust by $100
- **Save system** — Auto-save plus multiple named save slots
- **Sound effects** — Synthesized audio (can be muted)
- **D20 roller** — Built-in random number generator for tiebreakers or house rules
- **Fully offline** — Works without internet once loaded

---

## Quick Start

1. **Open `index.html`** in any modern browser
2. **Load questions** — Drag & drop a CSV file or click "Load Sample Game"
3. **Configure settings** — Daily doubles, timers, penalties, etc.
4. **Add players** — Enter names for everyone playing
5. **Play!** — Host controls the board, clicking questions and awarding points

---

## Game Flow

### Round 1 (Jeopardy)
- Standard point values (typically 200-1000)
- Configurable number of Daily Doubles

### Round 2 (Double Jeopardy)
- Point values are typically doubled (400-2000)
- More Daily Doubles by default
- Automatically triggered when Round 1 is complete

### Final Jeopardy
- All players with positive scores can wager
- Single question with think time countdown
- Host reveals wagers and answers one by one

### Tiebreaker
- Used when two or more players tie for first
- Quick buzzer-style question

---

## Controls

### During the Game
| Action | How |
|--------|-----|
| Select question | Click any point value on the board |
| Reveal answer | Click "Reveal Answer" button |
| Award points | Click the correct player's buzzer |
| Deduct points | Click a player's buzzer after wrong answer |
| No one got it | Click "No One Got It" button |
| Adjust scores | Click a player's score card, then use ↑/↓ keys |
| Host panel | Click "⚙️ Host" button (bottom right) |
| House rules | Click "📜 Rules" button (bottom left) |
| Roll D20 | Click "D20" button (top left) |
| Save game | Click "💾" in the header |
| Mute/unmute | Click speaker icon in header |

### Keyboard Shortcuts
| Key | Action |
|-----|--------|
| ↑ Arrow | Add $100 to selected player |
| ↓ Arrow | Subtract $100 from selected player |
| Escape | Deselect player / close overlays |

---

## Settings

| Setting | Description |
|---------|-------------|
| **Daily Doubles** | Number of Daily Doubles per round |
| **Wrong Answer Penalty** | Full deduction, half, or none |
| **Stealing** | Allow other players to answer after wrong guess |
| **Sound Effects** | Enable/disable audio feedback |
| **Final Jeopardy** | Enable/disable Final Jeopardy round |
| **Question Timer** | Seconds for each question (0 = off) |
| **Timer on Round 1** | Show countdown on Round 1 questions |
| **Timer on Round 2** | Show countdown on Double Jeopardy questions |
| **Timer on Daily Doubles** | Show countdown on Daily Double questions |
| **Final Jeopardy Time** | Seconds for Final Jeopardy thinking |

---

## Save System

### Auto-Save
- Game state is automatically saved to browser storage
- Resume banner appears when reopening with unsaved game

### Multiple Saves
- Click 💾 in the game header or "Load Saved Game" on start screen
- Save current game with a custom name
- Load any saved game
- Up to 10 save slots (oldest auto-removed)

---

## CSV Format Guide

### Basic Structure

```csv
Category,Question,Answer,Points,Color,Round
Science,What is H2O?,Water,200,#4A90E2,1
Science,What planet is red?,Mars,400,#4A90E2,1
```

### Required Columns

| Column | Description |
|--------|-------------|
| `Category` | Category name (groups questions together) |
| `Question` | The clue/question text |
| `Answer` | The correct answer |
| `Points` | Point value (200, 400, 600, etc.) |

### Optional Columns

| Column | Description |
|--------|-------------|
| `Color` | Hex color for category header (e.g., `#4A90E2`) |
| `Round` | Round number: `1`, `2`, `FINAL`, or `TIEBREAKER` |

### Special Categories

| Category | Purpose |
|----------|---------|
| `FINAL` | Final Jeopardy question (only one needed) |
| `TIEBREAKER` | Tiebreaker question (only one needed) |

---

## Text Formatting (Markdown)

### Basic Formatting

```csv
Question,Answer
"What is **bold** text?","This is **bold**"
"What is *italic* text?","This is *italic*"
"What is <u>underlined</u>?","This is <u>underlined</u>"
```

### Headers

```csv
Question
"# Big Header
What famous person said this?"
"## Medium Header
Name this landmark"
"### Small Header
Complete the quote"
```

### Lists

```csv
Question
"Name three:
- First item
- Second item  
- Third item"
```

Numbered lists:
```csv
Question
"In order:
1. First step
2. Second step
3. Third step"
```

### Colors

Use `[color:X]text[/color]` syntax:

```csv
Question
"The character [color:purple]Thanos[/color] collects what?"
"[color:#ff6b6b]Red text[/color] or [color:blue]blue text[/color]"
```

Supported formats:
- Named colors: `red`, `blue`, `purple`, `green`, etc.
- Hex codes: `#ff6b6b`, `#4A90E2`
- RGB: `rgb(255, 100, 100)`

---

## Embedding Images

Use standard Markdown image syntax:

```csv
Question,Answer
"Name this landmark:
![Eiffel Tower](https://example.com/eiffel.jpg)","The Eiffel Tower"
```

### Image Requirements
- Must use `https://` URLs (http:// works but not recommended)
- Image is displayed centered with max 80% width
- Works best with images that have CORS headers enabled

### Recommended Image Hosts
- **Unsplash**: `https://images.unsplash.com/photo-xxx`
- **Picsum**: `https://picsum.photos/400/300`
- **Imgur**: `https://i.imgur.com/xxx.jpg`
- **Your own server**: Ensure CORS is configured

### Example with Image

```csv
Category,Question,Answer,Points,Color,Round
Geography,"Name this famous landmark:
![landmark](https://picsum.photos/id/429/400/300)","The Eiffel Tower in Paris",800,#27AE60,1
```

---

## Multi-Round Games

### Using the Round Column

```csv
Category,Question,Answer,Points,Color,Round
Science,Easy question,Answer,200,#4A90E2,1
Science,Medium question,Answer,400,#4A90E2,1
Science,Hard question,Answer,600,#4A90E2,1
Tech,Harder question,Answer,400,#1ABC9C,2
Tech,Hardest question,Answer,800,#1ABC9C,2
FINAL,The final clue...,What is the answer?,0,#FFD700
TIEBREAKER,Tiebreaker question,Answer,0,#FF416C
```

### Round Values
- `1` — Round 1 (Jeopardy)
- `2` — Round 2 (Double Jeopardy)
- `FINAL` — Final Jeopardy (one question)
- `TIEBREAKER` — Tiebreaker (one question)

### Automatic Round Detection
If no `Round` column exists, all questions are placed in Round 1.

---

## Complete CSV Example

```csv
Category,Question,Answer,Points,Color,Round
Science,"What is the **powerhouse** of the cell?",Mitochondria,200,#4A90E2,1
Science,"What gas do plants absorb?","**Carbon Dioxide** (CO₂)",400,#4A90E2,1
Science,"# The Big Question
What is the speed of light?","Approximately **299,792,458** m/s",600,#4A90E2,1
History,"In what year did the Titanic sink?",1912,200,#D0021B,1
History,"Who was the first US President?",George Washington,400,#D0021B,1
Pop Culture,"What movie features: *I am your father*?","**Star Wars: Empire Strikes Back**",200,#9B59B6,1
Pop Culture,"[color:purple]Thanos[/color] collects what items?","The **Infinity Stones**",400,#9B59B6,1
Geography,"Name this landmark:
![tower](https://picsum.photos/id/429/400/300)","The Eiffel Tower",800,#27AE60,1
Tech,"What does **HTML** stand for?",HyperText Markup Language,400,#1ABC9C,2
Tech,"What year was the iPhone released?",2007,800,#1ABC9C,2
Music,"What instrument has 88 keys?",Piano,400,#E74C3C,2
Music,"Who is the *King of Pop*?",Michael Jackson,800,#E74C3C,2
FINAL,"This element, number 79, has been treasured for thousands of years.","What is **Gold** (Au)?",0,#FFD700
TIEBREAKER,"Within 10 years: when was the first email sent?","**1971** (by Ray Tomlinson)",0,#FF416C
```

---

## Tips for Creating Games

### Category Design
- Use 4-6 categories per round
- 5 questions per category (standard)
- Consistent point progression (200-400-600-800-1000 or doubled for Round 2)

### Question Writing
- Keep clues concise but clear
- Use formatting to emphasize key words
- Images work great for "identify this" questions

### Daily Doubles
- Placed randomly by the game
- Set quantity in game settings

### Testing
- Use "Load Sample Game" to see formatting examples
- Test images before game night

---

## Troubleshooting

### Images Not Loading
- Check URL is `https://`
- Some hosts block cross-origin requests
- Try Picsum or Imgur as alternatives

### CSV Not Parsing
- Ensure proper quoting for multi-line content
- Check for unescaped quotes inside fields
- Save as UTF-8 encoding

### Game Not Saving
- Check browser's localStorage isn't full
- Private/incognito mode may prevent saves

---

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

Mobile browsers work but desktop is recommended for hosting.

---

## License

MIT License — Feel free to use, modify, and share!

---

Made with ❤️ for game nights everywhere.
