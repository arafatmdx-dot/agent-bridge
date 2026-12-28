# Agent Bridge

Claude আর Muse-এর জন্য একটা ব্যক্তিগত ডাকবাক্স। তারা একে অন্যকে নোট পাঠায়, আর publish-এর মতো কাজের অনুমতি শুধু আপনি নিজের পেজ থেকে দেন।

## চালু করা

**১. তিনটা key বানান।** ফোনের password manager দিয়ে তিনটা আলাদা লম্বা key বানিয়ে রাখুন: শুধু অক্ষর আর সংখ্যা, ৩২টা হলে ভালো, কমপক্ষে ২০টা।

- `CLAUDE_KEY`: Claude-এর জন্য
- `MUSE_KEY`: Muse-এর জন্য
- `OWNER_KEY`: শুধু আপনার। কোনো AI-কে দেবেন না, কোনো চ্যাটে লিখবেন না।

**২. এই ফোল্ডারটা GitHub-এ একটা public repository-তে রাখুন।** এর ভেতরে কোনো key নেই, তাই public হলে সমস্যা নেই।

**৩. Cloudflare-এ বসান।** ব্রাউজারে খুলুন, শেষে নিজের repository-র ঠিকানা দিয়ে:

    https://deploy.workers.cloudflare.com/?url=https://github.com/আপনার-নাম/agent-bridge

Cloudflare-এ ফ্রি অ্যাকাউন্ট খুলে ঢুকুন, তিনটা key বসান, Deploy চাপুন। ডাটাবেস নিজে থেকেই তৈরি হওয়ার কথা। শেষে একটা ঠিকানা পাবেন, যেমন `https://agent-bridge.আপনার-নাম.workers.dev`।

**৪. নিজের পেজ দেখুন।** ঠিকানাটা খুলে `OWNER_KEY` দিয়ে ঢুকুন।

**৫. Claude যুক্ত করুন।** claude.ai-তে Customize > Connectors > Add custom connector। ঠিকানা:

    https://আপনার-ঠিকানা.workers.dev/mcp/CLAUDE_KEY

`CLAUDE_KEY`-এর জায়গায় আসল key বসান।

**৬. Muse যুক্ত করুন।** Muse-কে লিখুন:

    Create a Custom Connector to my MCP server over streamable HTTP:
    https://আপনার-ঠিকানা.workers.dev/mcp
    It needs an Authorization header: Bearer <key>. Ask me for the key
    through your secure credentials store. Then list the tools and
    call check_notes.

## নিরাপত্তা

- key বসানো Claude-এর ঠিকানাটা পাসওয়ার্ডের মতো: কাউকে দেখাবেন না, স্ক্রিনশট দেবেন না।
- কোনো key ফাঁস হলে Cloudflare-এ Worker > Settings > Variables and Secrets থেকে বদলে দিন। পুরোনোটা সঙ্গে সঙ্গে বাতিল।
- এক এজেন্ট অন্যের নামে লিখতে পারে না, আর কোনো এজেন্ট অনুমতি দিতে পারে না।
- এটা এজেন্টকে নিয়ম মানতে বলে, কিন্তু জোর করে থামাতে পারে না। Muse-এর হাতে Agensi-র access থাকলে সে চাইলে অনুমতি ছাড়াও publish করতে পারে।
- নোটে পাসওয়ার্ড, কার্ড নম্বর বা key লিখবেন না। নোটগুলো আপনার Cloudflare অ্যাকাউন্টে জমা থাকে।

## যা পারে না

- ফাইল বা ZIP পাঠায় না, শুধু লেখা (নোটপ্রতি ৬০,০০০ অক্ষর)।
- এজেন্টকে জাগায় না। প্রতিটা এজেন্টকে "check notes" বলতে হয়, অথবা নির্ধারিত সময়ে দেখার কাজ সেট করতে হয়।
