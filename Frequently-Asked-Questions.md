<html>
<body>
<!--StartFragment--><html><head></head><body><h1>❓ Frequently Asked Questions</h1>
<p>Common questions about the Welcome System.</p>
<hr>
<h2>📚 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/3297abac-a091-4443-b4fa-78f1ee41d71c#general-questions">General Questions</a></li>
<li><a href="https://claude.ai/chat/3297abac-a091-4443-b4fa-78f1ee41d71c#setup--configuration">Setup &amp; Configuration</a></li>
<li><a href="https://claude.ai/chat/3297abac-a091-4443-b4fa-78f1ee41d71c#welcome-messages">Welcome Messages</a></li>
<li><a href="https://claude.ai/chat/3297abac-a091-4443-b4fa-78f1ee41d71c#leave-messages">Leave Messages</a></li>
<li><a href="https://claude.ai/chat/3297abac-a091-4443-b4fa-78f1ee41d71c#auto-roles">Auto Roles</a></li>
<li><a href="https://claude.ai/chat/3297abac-a091-4443-b4fa-78f1ee41d71c#embeds--customization">Embeds &amp; Customization</a></li>
<li><a href="https://claude.ai/chat/3297abac-a091-4443-b4fa-78f1ee41d71c#technical-questions">Technical Questions</a></li>
<li><a href="https://claude.ai/chat/3297abac-a091-4443-b4fa-78f1ee41d71c#troubleshooting">Troubleshooting</a></li>
</ul>
<hr>
<h2>General Questions</h2>
<h3>Q: What is this welcome system?</h3>
<p><strong>A:</strong> An advanced Discord bot feature that automatically:</p>
<ul>
<li>Sends welcome messages when members join</li>
<li>Sends leave messages when members leave</li>
<li>Assigns roles to new members</li>
<li>Tracks statistics and more</li>
</ul>
<h3>Q: Is it free to use?</h3>
<p><strong>A:</strong> Yes! All core features are completely free.</p>
<h3>Q: What permissions does the bot need?</h3>
<p><strong>A:</strong> Minimum required:</p>
<ul>
<li><strong>View Channel</strong> - To see the welcome channel</li>
<li><strong>Send Messages</strong> - To send welcome messages</li>
<li><strong>Embed Links</strong> - For embed messages</li>
<li><strong>Manage Roles</strong> - For auto-role feature</li>
<li><strong>Manage Messages</strong> - For auto-delete feature</li>
</ul>
<h3>Q: Does it work on mobile?</h3>
<p><strong>A:</strong> Yes! All commands and features work perfectly on Discord mobile app.</p>
<h3>Q: Can I use it in multiple servers?</h3>
<p><strong>A:</strong> Yes! Each server has its own independent configuration.</p>
<h3>Q: Is my data safe?</h3>
<p><strong>A:</strong> Yes! Only configuration data is stored (channel IDs, messages, settings). No personal user data is collected.</p>
<hr>
<h2>Setup &amp; Configuration</h2>
<h3>Q: How do I start setting up?</h3>
<p><strong>A:</strong> Run this command:</p>
<pre><code>/welcome setup
</code></pre>
<p>Follow the interactive wizard!</p>
<p>Alternatively, see <a href="https://claude.ai/chat/quick-start.md">Quick Start Guide</a>.</p>
<h3>Q: Do I need to be server owner?</h3>
<p><strong>A:</strong> No, but you need <strong>Administrator</strong> permission or a role the server owner has given access to <code>/welcome</code> commands.</p>
<h3>Q: How long does setup take?</h3>
<p><strong>A:</strong></p>
<ul>
<li><strong>Quick setup:</strong> 2-3 minutes</li>
<li><strong>Full setup with customization:</strong> 5-10 minutes</li>
</ul>
<h3>Q: Can I change settings after setup?</h3>
<p><strong>A:</strong> Yes! Run any command again to update settings. Nothing is permanent except reset.</p>
<h3>Q: What if I mess up configuration?</h3>
<p><strong>A:</strong> You can always:</p>
<ul>
<li>Edit individual settings</li>
<li>Test with <code>/welcome test</code></li>
<li>Reset everything with <code>/welcome reset</code></li>
</ul>
<h3>Q: Do I need MongoDB or a database?</h3>
<p><strong>A:</strong> Yes, the bot uses MongoDB to store configurations. The bot developer should have this set up.</p>
<hr>
<h2>Welcome Messages</h2>
<h3>Q: How many welcome messages can I have?</h3>
<p><strong>A:</strong> Unlimited! Add as many as you want with:</p>
<pre><code>/welcome message type:Welcome Message
</code></pre>
<h3>Q: How does the bot choose which message to send?</h3>
<p><strong>A:</strong> Random selection based on weight:</p>
<ul>
<li>Higher weight = more likely to appear</li>
<li>Weight 1-10 scale</li>
<li>Equal weights = equal chances</li>
</ul>
<p><strong>Example:</strong></p>
<ul>
<li>Message A (weight: 5) = 50% chance</li>
<li>Message B (weight: 3) = 30% chance</li>
<li>Message C (weight: 2) = 20% chance</li>
</ul>
<h3>Q: Can I delete old messages?</h3>
<p><strong>A:</strong> Currently, you need to reset and re-add messages:</p>
<pre><code>/welcome reset
</code></pre>
<p>Then add new messages.</p>
<h3>Q: What placeholders are available?</h3>
<p><strong>A:</strong> Available placeholders:</p>

Placeholder | Output | Example
-- | -- | --
{user} | Mention | @JohnDoe
{username} | Username | JohnDoe
{usertag} | User#Tag | JohnDoe#1234
{server} | Server name | My Cool Server
{memberCount} | Total members | 1,234
{createdAt} | Account creation | Jan 15, 2024


<h3>Q: Can I use emojis in messages?</h3>
<p><strong>A:</strong> Yes! Use Unicode emojis or Discord emojis:</p>
<pre><code>Welcome {user}! 🎉👋
Welcome {user}! :wave: :tada:
</code></pre>
<h3>Q: Can I mention roles or channels in messages?</h3>
<p><strong>A:</strong> Yes!</p>
<pre><code>Welcome {user}! Check out &lt;#rules-channel&gt; and grab the &lt;@&amp;member-role&gt; role!
</code></pre>
<h3>Q: How do I make messages multi-line?</h3>
<p><strong>A:</strong> In the modal, press Enter/Return to create new lines:</p>
<pre><code>Welcome {user}!

We're glad you're here.
Check out the rules!
</code></pre>
<h3>Q: Can welcome messages have images?</h3>
<p><strong>A:</strong></p>
<ul>
<li>❌ Not in text messages directly</li>
<li>✅ Yes in embeds (set embed image URL)</li>
<li>✅ Coming soon: Custom welcome cards</li>
</ul>
<h3>Q: Can I test messages before enabling?</h3>
<p><strong>A:</strong> Yes! Always test:</p>
<pre><code>/welcome test type:Welcome Message
</code></pre>
<hr>
<h2>Leave Messages</h2>
<h3>Q: How do leave messages work?</h3>
<p><strong>A:</strong> Same as welcome messages, but triggered when someone leaves the server.</p>
<h3>Q: Can I use different channels for welcome and leave?</h3>
<p><strong>A:</strong> Yes!</p>
<pre><code>/welcome channel type:Welcome Channel channel:#welcome
/welcome channel type:Leave Channel channel:#logs
</code></pre>
<h3>Q: Why can't I mention users in leave messages?</h3>
<p><strong>A:</strong> The user already left, so mentioning doesn't work. Use <code>{username}</code> instead:</p>
<pre><code>❌ {user} has left (can't mention)
✅ {username} has left
</code></pre>
<h3>Q: Do I need leave messages?</h3>
<p><strong>A:</strong> No, they're optional. Only enable</p></body></html><!--EndFragment-->
</body>
</html>