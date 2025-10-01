# 🔧 Troubleshooting Guide

Common issues and how to fix them.

---

## 🚨 Quick Diagnostics

Before diving into specific issues, run these commands:

```bash
# Step 1: Check configuration
/welcome status

# Step 2: Test the system
/welcome test type:Welcome Message

# Step 3: Check bot permissions
# Go to channel settings → Permissions → [Bot Name]
```

---

## ❌ Welcome Messages Not Appearing

### Issue: New members join but no welcome message

**Symptoms:**
- Member joins server
- No message appears in welcome channel
- No errors in console

**Solution Steps:**

#### 1. Verify Welcome System is Enabled
```bash
/welcome status
```

Look for:
```
🎉 Welcome Messages
Status: ❌ Disabled  ← Problem!
```

**Fix:**
```bash
/welcome toggle feature:Welcome Messages enabled:True
```

#### 2. Check Channel Configuration
```bash
/welcome status
```

Look for:
```
Channel: ⚠️ Not set  ← Problem!
```

**Fix:**
```bash
/welcome channel type:Welcome Channel channel:#welcome
```

#### 3. Verify Messages Exist
```bash
/welcome status
```

Look for:
```
Messages: 0  ← Problem!
```

**Fix:**
```bash
/welcome message type:Welcome Message
# Add at least one message
```

#### 4. Check Bot Permissions

The bot needs these permissions in the welcome channel:

✅ **View Channel**
✅ **Send Messages**
✅ **Embed Links** (if using embeds)
✅ **Attach Files** (for future features)

**How to Check:**
1. Go to your welcome channel
2. Click settings (⚙️)
3. Go to **Permissions**
4. Find your bot
5. Verify permissions above

#### 5. Test Manually
```bash
/welcome test type:Welcome Message
```

If test works but real welcomes don't:
- Check if bot is online
- Verify bot has "View Members" intent enabled
- Restart bot

---

## 🎭 Auto Role Not Working

### Issue: New members don't receive roles automatically

**Symptoms:**
- Welcome message appears
- Role is not assigned
- No error message

**Solution Steps:**

#### 1. Check Auto Role Status
```bash
/welcome status
```

Look for:
```
🎭 Auto Role
Status: ❌ Disabled  ← Problem!
```

**Fix:**
```bash
/welcome toggle feature:Auto Role enabled:True
```

#### 2. Verify Role Configuration
```bash
/welcome status
```

Look for:
```
Role: Not configured  ← Problem!
```

**Fix:**
```bash
/welcome autorole role:@Member apply_to:Only Users delay:0
```

#### 3. Check Role Hierarchy

**The Problem:** Bot's role must be **above** the role being assigned.

**How to Fix:**
1. Go to **Server Settings**
2. Click **Roles**
3. Find your bot's role
4. **Drag it above** the role you want to assign
5. Click **Save Changes**

**Visual Guide:**
```
✅ Correct Hierarchy:
├── Admin
├── Moderator
├── [Bot Role]  ← Bot's role
├── Member      ← Role to assign
└── @everyone

❌ Wrong Hierarchy:
├── Admin
├── Moderator
├── Member      ← Role to assign
├── [Bot Role]  ← Bot's role (too low!)
└── @everyone
```

#### 4. Check Bot Permissions

Bot needs:
- ✅ **Manage Roles** permission

**How to Check:**
1. Server Settings → Roles
2. Click bot's role
3. Scroll to **Permissions**
4. Enable **Manage Roles**

#### 5. Verify Role is Assignable

Some roles cannot be assigned:
- ❌ @everyone (default role)
- ❌ Bot-managed roles (Discord, MEE6, etc.)
- ❌ Roles with "Managed" tag

**How to Check:**
1. Server Settings → Roles
2. Click the role
3. Look for "Managed by [Integration]" tag
4. If present, choose a different role

---

## 🖼️ Embeds Not Displaying

### Issue: Embed appears as plain text or doesn't show

**Symptoms:**
- Message sends but no embed
- Colors/formatting missing
- Thumbnail not showing

**Solution Steps:**

#### 1. Check Embed Permission
```bash
# Bot needs "Embed Links" permission
```

**Fix:**
1. Go to welcome channel
2. Settings → Permissions → [Bot]
3. Enable **Embed Links**

#### 2. Verify Embed is Enabled
```bash
/welcome status
```

Look for:
```
Type: text  ← Should be "embed"
```

**Fix:**
```bash
/welcome toggle feature:Welcome Embed enabled:True
```

#### 3. Check Embed Configuration
```bash
/welcome test type:Welcome Message
```

If test shows embed but real messages don't:
- Verify bot is online
- Check bot cache (restart bot)
- Verify embed was saved correctly

#### 4. Validate Color Code

Invalid colors cause issues:
```bash
✅ Valid: #5865F2
❌ Invalid: 5865F2 (missing #)
❌ Invalid: #5865F2G (invalid character)
```

**Fix:**
```bash
/welcome embed type:Welcome Embed
# Enter valid hex color: #5865F2
```

#### 5. Check Description Length

Max lengths:
- Title: 256 characters
- Description: 4096 characters
- Footer: 2048 characters

If exceeded, trim your text.

---

## ⏰ Auto-Delete Not Working

### Issue: Messages don't delete automatically

**Symptoms:**
- Welcome message appears
- Stays forever (doesn't delete)
- No errors

**Solution Steps:**

#### 1. Check Delete-After Setting
```bash
/welcome status
```

If not shown, it's set to 0 (disabled).

**Fix:**
```bash
/welcome delete-after type:Welcome Messages seconds:120
```

#### 2. Verify Bot Permissions

Bot needs:
- ✅ **Manage Messages** permission

**How to Fix:**
1. Welcome channel settings
2. Permissions → [Bot]
3. Enable **Manage Messages**

#### 3. Check Timer Range

Valid range: 0-300 seconds

```bash
✅ Valid: 120 (2 minutes)
❌ Invalid: 600 (too high, max is 300)
❌ Invalid: -10 (negative not allowed)
```

#### 4. Verify Message Sent by Bot

Bot can only delete its own messages.
- ✅ Message sent by bot → can delete
- ❌ Message sent by webhook → cannot delete

---

## 🔄 Placeholders Not Replacing

### Issue: {user} shows as literal text

**Symptoms:**
- Message shows: "Welcome {user}"
- Should show: "Welcome @Username"

**Solution Steps:**

#### 1. Check Placeholder Syntax

```bash
✅ Correct: {user}
❌ Wrong: {{user}}
❌ Wrong: {User} (capital U)
❌ Wrong: <user>
❌ Wrong: [user]
```

#### 2. Verify Message Was Saved

After editing, always check:
```bash
/welcome status
```

#### 3. Test Placeholders
```bash
/welcome test type:Welcome Message
```

If test shows correct placeholders but real messages don't:
- Restart bot
- Clear bot cache
- Reconfigure message

#### 4. Check Leave Message Special Case

For **leave messages**, `{user}` won't mention (member already left).

Use instead:
```bash
✅ {username} - Shows username
❌ {user} - Can't mention (they left)
```

---

## 🚫 Commands Not Appearing

### Issue: Can't find /welcome commands

**Symptoms:**
- Type `/welcome` - nothing happens
- Commands not in autocomplete
- "Unknown command" error

**Solution Steps:**

#### 1. Check Bot is Online

Look for green status in member list.

#### 2. Wait for Command Sync

After bot starts, commands take 1-5 minutes to sync.

#### 3. Re-invite Bot with Correct Scopes

Bot invite needs:
- ✅ `applications.commands` scope
- ✅ Required permissions

**Get new invite link:**
1. Discord Developer Portal
2. Your Application → OAuth2 → URL Generator
3. Select: `bot` + `applications.commands`
4. Select required permissions
5. Copy and use new invite link

#### 4. Check Command Permissions

Server admins can disable commands:
1. Server Settings → Integrations
2. Find your bot
3. Check if `/welcome` is enabled

---

## 📊 Statistics Not Updating

### Issue: Statistics show 0 or old data

**Symptoms:**
- Status shows: "Total Welcomes: 0"
- Numbers don't increase
- Last welcome shows old date

**Solution Steps:**

#### 1. Check Database Connection

Look for console message:
```
✅ Connected to MongoDB
```

If not connected:
- Check MongoDB URI
- Verify database is running
- Check network connection

#### 2. Verify Statistics Tracking

Statistics only update when:
- ✅ Welcome system is **enabled**
- ✅ Messages successfully send
- ✅ Database connection is working

#### 3. Force Statistics Update

```bash
# Trigger a welcome
/welcome test type:Welcome Message

# Check if counter increased
/welcome status
```

If test doesn't increase counter:
- Check database write permissions
- Verify schema is correct
- Check console for errors

---

## 🔐 Permission Errors

### Issue: "You don't have permission" error

**Symptoms:**
```
❌ You do not have permission to use this command
```

**Solution:**

#### For Server Owners:
You should always have access. If not:
1. Verify you're the server owner
2. Try with a different account

#### For Administrators:
Commands require **Administrator** permission by default.

**Check your roles:**
1. Server Settings → Members
2. Find yourself
3. Check if your role has **Administrator**

#### For Custom Permissions:
Server owner can adjust:
1. Server Settings → Integrations
2. Find bot → Commands
3. Click `/welcome`
4. Adjust required permissions

---

## 💾 Configuration Not Saving

### Issue: Settings reset after restart

**Symptoms:**
- Configure welcome system
- Restart bot
- Configuration is gone

**Solution Steps:**

#### 1. Check Database Connection
```javascript
// In console, look for:
✅ Connected to MongoDB
```

**If not connected:**
- Verify MongoDB URI in config
- Check database is running
- Test connection string

#### 2. Verify Database Persistence

**For MongoDB Atlas:**
- Check cluster is not paused
- Verify connection IP is whitelisted
- Check user has write permissions

**For Local MongoDB:**
- Ensure mongod service is running
- Check data directory permissions
- Verify no disk space issues

#### 3. Check for Save Errors

Look in console for:
```
❌ Error saving config: [error message]
```

Common causes:
- Database connection lost
- Validation errors
- Disk space full
- Permission issues

---

## 🐛 Bot Not Responding

### Issue: Bot online but doesn't respond

**Symptoms:**
- Bot shows online (green dot)
- Commands don't work
- No response at all

**Solution Steps:**

#### 1. Check Bot Intents

Bot needs these Gateway Intents:
- ✅ `GUILDS`
- ✅ `GUILD_MEMBERS` (for welcome events)
- ✅ `GUILD_MESSAGES` (if using prefix commands)

**How to enable:**
1. Discord Developer Portal
2. Your Application → Bot
3. Scroll to **Privileged Gateway Intents**
4. Enable required intents
5. **Restart bot**

#### 2. Verify Event Handlers

Check that `guildMemberAdd` event is registered:

```javascript
// Should see in startup logs:
✅ Loaded event: guildMemberAdd
✅ Loaded event: interactionCreate
```

#### 3. Check for Errors

Look in console for:
```
❌ Error: [error message]
```

#### 4. Restart Bot

Sometimes a simple restart fixes issues:
1. Stop bot process
2. Wait 10 seconds
3. Start bot again
4. Wait for "Ready!" message

---

## 📱 Modal Issues

### Issue: Modal doesn't open or times out

**Symptoms:**
- Click button - nothing happens
- Modal opens but can't submit
- "Modal timeout" error

**Solution Steps:**

#### 1. Modal Timeout

Modals expire after 15 minutes.

**Fix:** Fill and submit within 15 minutes.

#### 2. Button Not Responding

- Clear Discord cache
- Restart Discord app
- Try on different device

#### 3. Can't Submit Modal

Check:
- All required fields filled
- Character limits not exceeded
- Valid formatting (e.g., hex colors)

---

## 🔍 Testing Issues

### Issue: Test command fails

**Symptoms:**
```bash
/welcome test type:Welcome Message
```
```
❌ Test failed. Please check your configuration.
```

**Solution Steps:**

#### 1. Check Configuration Exists
```bash
/welcome status
```

Must have:
- ✅ Channel set
- ✅ At least 1 message
- ✅ Message type configured

#### 2. Verify Test Permissions

Test sends ephemeral message. Bot needs:
- ✅ Send Messages
- ✅ Embed Links (if using embeds)

#### 3. Check for Specific Errors

Look in console for detailed error:
```
Test error: [specific error message]
```

---

## 🆘 Still Having Issues?

### Diagnostic Checklist

Run through this complete checklist:

```
✅ Bot is online
✅ Bot has Administrator permission
✅ Welcome system is enabled
✅ Welcome channel is set
✅ At least 1 message configured
✅ Message type is set (text/embed/both)
✅ Bot has required channel permissions
✅ Database is connected
✅ Gateway intents are enabled
✅ Bot role hierarchy is correct (for auto-role)
✅ Test command works
```

### Get Debug Information

```bash
# 1. Check status
/welcome status

# 2. Test system
/welcome test type:Welcome Message

# 3. Check console logs
# Look for errors or warnings

# 4. Verify bot version
# Ensure running Discord.js v14
```

### Report a Bug

If nothing works:

1. **Collect Information:**
   - Output of `/welcome status`
   - Error messages from console
   - Steps to reproduce
   - Bot version and Discord.js version

2. **Check Documentation:**
   - [[FAQ](https://claude.ai/chat/faq.md)](faq.md)
   - [[Command Reference](https://claude.ai/chat/commands.md)](commands.md)
   - [[Examples](https://claude.ai/chat/examples.md)](examples.md)

3. **Get Support:**
   - Join support server
   - Create detailed bug report
   - Include all collected information

---

## 💡 Prevention Tips

### Avoid Issues Before They Happen

**1. Always Test First**
```bash
/welcome test type:Welcome Message
```

**2. Check Status Regularly**
```bash
/welcome status
```

**3. Keep Bot Updated**
- Update to latest version
- Check changelog for breaking changes

**4. Monitor Console Logs**
- Watch for warnings
- Fix errors immediately

**5. Backup Configuration**
- Document your settings
- Screenshot important configs
- Keep role IDs noted

---

**Need More Help?** Check [[FAQ](https://claude.ai/chat/faq.md)](faq.md) or join our support server!

**Last Updated:** October 2025