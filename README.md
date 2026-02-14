# gn-math Game Site

A game gallery website where each game has its own dedicated HTML page.

## Structure

```
.
├── index.html          # Main gallery page
├── script.js           # Gallery functionality
├── style.css           # Gallery styles
├── games/              # Game files directory
│   ├── game-template.html    # Template for new games
│   └── [game-name].html      # Individual game files
└── README.md
```

## How to Add a New Game

### Method 1: Using the Template

1. **Copy the template**
   ```
   Copy games/game-template.html to games/your-game-name.html
   ```

2. **Update the game file** (`games/your-game-name.html`):
   - Change the `<title>` tag to your game name
   - Update the `.game-title` div with your game name
   - Replace the placeholder content in `.game-content` with your game code
   - Add any game-specific styles in a `<style>` tag
   - Add any game-specific scripts in a `<script>` tag

3. **Update zones.json** (if using):
   Add an entry for your game:
   ```json
   {
     "id": 123,
     "name": "Your Game Name",
     "slug": "your-game-name",
     "cover": "{COVER_URL}/your-game-cover.png",
     "url": "local"
   }
   ```

### Method 2: Paste External Game Code

If you have a complete game HTML file from elsewhere:

1. **Create a new file**: `games/your-game-name.html`

2. **Paste the game code** into the file

3. **Add navigation header** (optional but recommended):
   ```html
   <div style="background: rgba(0,0,0,0.3); padding: 15px; display: flex; justify-content: space-between;">
       <h2>Your Game Name</h2>
       <a href="../index.html" style="color: white; text-decoration: none; padding: 8px 16px; background: #4CAF50; border-radius: 5px;">← Back to Gallery</a>
   </div>
   ```

4. **Update zones.json** as described above

## Game Template Features

The template (`games/game-template.html`) includes:

- **Dark mode toggle** - Synced with localStorage
- **Fullscreen mode** - Press ESC to exit
- **Back to gallery button** - Easy navigation
- **Responsive design** - Works on all screen sizes
- **Clean styling** - Consistent with the main site

## Gallery Features

The main gallery (`index.html`) includes:

- **Search** - Filter games by name
- **Sort options** - Sort by name, ID, or popularity
- **Dark mode** - Toggle between light and dark themes
- **Save/Load data** - Persist localStorage and cookies
- **Ad support** - Revenue generation through ads

## File Naming Convention

Game files should use lowercase with hyphens:
- ✅ `game-name.html`
- ✅ `super-mario-bros.html`
- ✅ `2048-game.html`
- ❌ `Game Name.html`
- ❌ `game_name.html`

## zones.json Format

```json
[
  {
    "id": 1,
    "name": "Game Display Name",
    "slug": "game-file-name",
    "cover": "{COVER_URL}/cover-image.png",
    "url": "local"
  }
]
```

**Fields:**
- `id` - Unique identifier
- `name` - Display name in the gallery
- `slug` - Filename without `.html` extension
- `cover` - Cover image URL (use placeholders or full URLs)
- `url` - Set to `"local"` for local files, or full URL for external games

## Notes

- Games are self-contained HTML files - they can include inline CSS and JavaScript
- The gallery uses a CDN for loading game metadata and covers
- Dark mode preference is stored in localStorage and shared across all pages
- Each game page can be accessed directly via `games/[slug].html`

## Migration from Old System

The previous version loaded games via iframe from external sources. This new structure:
- ✅ Loads faster (no external fetches)
- ✅ Works offline
- ✅ Easier to manage and update
- ✅ Better SEO (separate pages)
- ✅ Cleaner URLs

### Using the Migration Tool

The easiest way to migrate your games from the CDN:

1. **Open `migrate-games.html` in your browser**

2. **Click "Load Games from zones.json"** - This fetches your game list

3. **Download games individually or in batch:**
   - Click "Download & Save" for individual games
   - Click "Download All CDN Games" to get them all at once

4. **Save the downloaded files** to your `games/` folder

5. **Generate updated zones.json:**
   - Click "Generate Updated zones.json"
   - Replace your old zones.json with the downloaded file

### Manual Migration

To migrate an external game manually:
1. Fetch the HTML content from the CDN
2. Save it as a new file in `games/`
3. Add the back button navigation (optional - migration tool does this automatically)
4. Update zones.json with the new slug

### Transition Period

During migration, the site handles both local and CDN games:
- **Local games** (with `"url": "local"` or a `slug` field) navigate to the game page
- **CDN games** (with CDN URLs) open in a new window/tab
- **External games** (starting with `http`) navigate directly
