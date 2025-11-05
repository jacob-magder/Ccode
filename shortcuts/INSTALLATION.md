# Installation Guide

Complete step-by-step guide to install and configure all shortcuts.

## Prerequisites

- iOS 15+ or macOS Monterey+ (some shortcuts require newer versions)
- Shortcuts app (pre-installed on Apple devices)
- iCloud Drive enabled (recommended for cross-device sync)
- Internet connection for initial setup

---

## Quick Install

### For Each Shortcut:

1. **Open the JSON file** in this repository
2. **Understand the structure**: Each JSON describes a shortcut's actions
3. **Create manually in Shortcuts app**:
   - Open Shortcuts app
   - Tap "+" to create new shortcut
   - Follow the actions listed in the JSON "actions" array
   - Each "step" is one action block
   - Match action names and parameters

### Example: Installing "Super Clipboard Manager"

```json
{
  "step": 1,
  "action": "Get Clipboard",
  "description": "Get current clipboard content"
}
```

In Shortcuts app:
1. Tap "+" for new shortcut
2. Search for "Get Clipboard"
3. Add the action
4. Continue with step 2, 3, etc.

---

## Detailed Installation by Category

### Productivity Shortcuts

#### Super Clipboard Manager
**Required Setup:**
1. Create folder: iCloud Drive/Shortcuts/
2. First run initializes clipboard-history.json
3. Optional: Add to Home Screen
4. Optional: Create automation → App Open → Run shortcut

**Permissions Needed:**
- Files and Folders access
- Clipboard access

---

#### Smart Meeting Notes
**Required Setup:**
1. Grant Calendar access
2. Choose default save location:
   - Notes app: Grant Notes access
   - Files: Choose folder in iCloud Drive
3. Customize template if desired

**Permissions Needed:**
- Calendar (read)
- Notes or Files (write)

---

#### Focus Mode Scheduler
**Required Setup:**
1. Grant Calendar access
2. Grant Location access (for location-based features)
3. Create Focus modes:
   - Go to Settings → Focus
   - Create: Work, Personal, Do Not Disturb modes
4. Set up automation:
   - Open Shortcuts → Automation
   - Create Personal Automation
   - Trigger: Time of Day (9:00 AM, 1:00 PM, 5:00 PM)
   - Add this shortcut
   - Disable "Ask Before Running"

**Permissions Needed:**
- Calendar
- Location Services
- Focus (system access)

---

### Formatting Shortcuts

#### Pages Smart Formatter
**Required Setup:**
1. No special setup needed
2. Optional: Create custom templates
3. Optional: Save common formats

**Usage:**
1. Copy text to clipboard
2. Run shortcut
3. Select format
4. Fill in prompts
5. Paste into Pages

---

#### Text Transformer Pro
**Required Setup:**
1. No special setup needed
2. Enable in Share Sheet:
   - Edit shortcut → Settings
   - Enable "Show in Share Sheet"
   - Select "Text"

**Quick Access:**
- Add to Home Screen
- Add to Today widget
- Assign Siri phrase: "Transform text"

---

#### Smart Table Generator
**Required Setup:**
1. No special setup needed
2. Test with sample data:

```csv
Name,Age,City
John,30,NYC
Jane,25,LA
Bob,35,Chicago
```

---

### Developer Shortcuts

#### Git Commit Genius
**Required Setup:**
1. **IMPORTANT**: Update project path
   - Edit shortcut
   - Find all "cd ~/Projects" commands
   - Replace with your actual git repo path

2. Test git access:
   - Open Terminal
   - Navigate to your project
   - Run: `git status` (should work)

3. Optional: Set default commit scope

**Example Path Configuration:**
```bash
# Original
cd ~/Projects && git status

# Your setup (example)
cd ~/Developer/MyProject && git status
```

**Permissions Needed:**
- Shell Script execution
- File access to git repositories

---

#### API Tester Pro
**Required Setup:**
1. Create storage: iCloud Drive/Shortcuts/api-history.json
2. First run initializes history
3. Optional: Save favorite endpoints

**Security Notes:**
- API keys and tokens are NOT stored persistently
- Re-enter sensitive credentials each session
- For persistent auth, use secure password manager

**Test with sample API:**
```
URL: https://api.github.com/users/octocat
Method: GET
Headers: None needed
```

---

#### Regex Playground
**Required Setup:**
1. No special setup needed
2. Pattern library is built-in

**Test Pattern:**
```
Pattern: ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
Test: user@example.com
Should match: ✅
```

---

### Media Shortcuts

#### Photo Watermark Batch Processor
**Required Setup:**
1. Grant Photos access
2. Grant Files access (for saving)
3. Test with 1-2 photos first
4. Customize watermark text

**Performance:**
- Processing 100 photos: ~2-3 minutes
- Processing time varies by operations selected
- High-quality images take longer

**Storage:**
- Processed photos saved to: iCloud Drive/Processed_Photos_[timestamp]/
- Original photos unchanged
- Option to save to Photos app

---

#### Video Toolkit Pro
**Required Setup:**
1. Grant Photos access (for video selection)
2. Grant Files access (for saving)
3. Test with short clips first

**Format Support:**
- Input: MOV, MP4, M4V, AVI
- Output: MP4 (recommended), MOV, M4V
- Audio: MP3, M4A, WAV, AIFF

**Compression Estimates:**
```
Mobile preset (720p):  ~60% size reduction
Web preset (1080p):    ~40% size reduction
Email preset (480p):   ~80% size reduction
```

---

### Automation Shortcuts

#### WiFi Automation Suite
**Required Setup:**

1. **Configure Network Names:**
   - Edit shortcut
   - Find: "Network Name equals 'Home'"
   - Replace 'Home' with YOUR home WiFi name
   - Repeat for 'Work'/'Office'

2. **Create Automation:**
   - Shortcuts app → Automation tab
   - Create Personal Automation
   - Trigger: "WiFi" → "When joining any network"
   - Select this shortcut
   - **Important**: Disable "Ask Before Running"
   - **Important**: Disable "Notify When Run" (optional)

3. **Configure VPN:**
   - If using VPN, configure in Settings first
   - Shortcut will toggle existing VPN connection

4. **Test:**
   - Disconnect from WiFi
   - Reconnect
   - Shortcut should run automatically

**Network Configuration Example:**
```javascript
// Your WiFi names (check Settings → WiFi)
Home Network: "Smith Family WiFi"
Work Network: "CompanyName-Guest"
Public WiFi: (any other network)

// Update in shortcut
If "Network Name equals 'Smith Family WiFi'"
If "Network Name contains 'CompanyName'"
```

**Logging:**
- Connection log saved to: iCloud Drive/Shortcuts/wifi-log.txt
- View history of all WiFi connections
- Includes timestamp and network name

---

## Permissions Overview

### Grant All Required Permissions:

**Settings → Shortcuts:**
- [x] Allow Running Scripts
- [x] Private Sharing (for iCloud sync)

**Settings → Privacy & Security:**
- [x] Location Services → Shortcuts
- [x] Calendar → Shortcuts
- [x] Photos → Shortcuts
- [x] Files and Folders → Shortcuts
- [x] Focus → Shortcuts

**First Run:**
- Each shortcut will prompt for specific permissions
- Tap "Allow" or "OK" when prompted
- Re-run shortcut after granting permissions

---

## Automation Setup Guide

### Types of Automations

#### 1. Time of Day
```
Example: Focus Mode Scheduler
- Runs at specific times (9 AM, 1 PM, 5 PM)
- Perfect for routine tasks
```

#### 2. Location
```
Example: Arriving Home
- Trigger: Arriving at Home location
- Run: WiFi Automation, disable VPN, etc.
```

#### 3. WiFi
```
Example: WiFi Automation Suite
- Trigger: Joining any network
- Automatic security and settings adjustment
```

#### 4. App Events
```
Example: Opening Camera
- Trigger: Opening Camera app
- Enable grid, HDR settings
```

### Creating Personal Automations

1. **Open Shortcuts app**
2. **Tap "Automation" tab**
3. **Tap "+" (top right)**
4. **Choose trigger type**
5. **Configure trigger details**
6. **Tap "Next"**
7. **Add shortcut to run**
8. **Tap "Next"**
9. **Disable "Ask Before Running"** (for seamless automation)
10. **Tap "Done"**

---

## Testing Your Installation

### Test Each Category:

#### Productivity Test
```
1. Copy text to clipboard
2. Run Super Clipboard Manager
3. Check history is saved
4. Restore a previous item
✅ Should show list of clipboard items
```

#### Formatting Test
```
1. Copy: "hello world this is a test"
2. Run Text Transformer Pro
3. Select "UPPERCASE"
4. Check clipboard
✅ Should contain: "HELLO WORLD THIS IS A TEST"
```

#### Developer Test
```
1. Run API Tester Pro
2. Method: GET
3. URL: https://api.github.com
4. Check response
✅ Should show formatted JSON response
```

#### Media Test
```
1. Select 1 photo
2. Run Photo Watermark Batch
3. Choose "Add Watermark"
4. Enter text: "Test"
5. Check result
✅ Should show watermarked photo
```

#### Automation Test
```
1. Check current WiFi name in Settings
2. Run WiFi Automation Suite manually
3. Check for appropriate response
✅ Should show notification with network-specific message
```

---

## Troubleshooting Installation

### Shortcut Won't Save
**Cause:** Too many actions or syntax error
**Solution:** Create in smaller sections, test each part

### Permissions Denied
**Cause:** Privacy settings
**Solution:**
1. Settings → Privacy & Security
2. Find the relevant permission
3. Enable for Shortcuts app

### Files Not Found
**Cause:** iCloud Drive path incorrect
**Solution:**
1. Open Files app
2. Verify folder structure
3. Update paths in shortcuts

### Automation Not Running
**Cause:** "Ask Before Running" enabled
**Solution:**
1. Edit automation
2. Toggle off "Ask Before Running"
3. Save

### Script Errors
**Cause:** Shell script permissions
**Solution:**
1. Settings → Shortcuts
2. Enable "Allow Running Scripts"
3. Re-run shortcut

---

## Post-Installation Setup

### Organize Your Shortcuts

1. **Create Folders:**
   - Productivity
   - Developer
   - Media
   - Automation
   - Utilities

2. **Add to Home Screen:**
   - Long-press shortcut
   - Share → Add to Home Screen
   - Choose icon and name

3. **Configure Siri:**
   - Edit shortcut → Settings
   - Add to Siri
   - Record custom phrase

4. **Add to Today Widget:**
   - iPhone: Swipe right on Home Screen
   - Mac: Notification Center
   - Add Shortcuts widget
   - Select shortcuts to display

---

## Backup Your Shortcuts

### Method 1: iCloud Sync
- Shortcuts sync automatically with iCloud
- Same Apple ID across devices
- Automatic updates

### Method 2: Manual Export
1. Open shortcut
2. Tap "..." → Share
3. Save to Files
4. Store backup location

### Method 3: JSON Documentation
- These JSON files serve as blueprints
- Rebuild from documentation if needed
- Version control with Git

---

## Updating Shortcuts

### When to Update:
- Bug fixes released
- New features added
- iOS/macOS updates
- Personal customization

### How to Update:
1. Export current version (backup)
2. Note your customizations
3. Import new version
4. Re-apply customizations
5. Test thoroughly

---

## Next Steps

After installation:

1. **Customize**: Modify shortcuts for your workflow
2. **Automate**: Set up automations for routine tasks
3. **Integrate**: Connect with your favorite apps
4. **Share**: Help others in the community
5. **Experiment**: Create your own shortcuts!

---

## Getting Help

**Resources:**
- README.md - Full documentation
- JSON files - Technical reference
- Apple Support - Official guides
- r/shortcuts - Community help

**Common Questions:**
- Check FAQ in README.md
- Search existing issues
- Ask the community

---

**Installation Complete! Enjoy your shortcuts!** 🎉
