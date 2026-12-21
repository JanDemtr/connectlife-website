ConnectLife Website v9 — AI Chatbot experiment (based on v8)

OPENING THE PROTOTYPE
1. Extract the entire ZIP to a normal folder; do not open inside ZIP.
2. Keep index.html, README.txt and media/ together.
3. Open index.html in Microsoft Edge or Google Chrome.
4. On the homepage, use the teal "Chat with AI" button near the top of the hero.

WHAT CHANGED
- A single homepage hero button was added to access the ConnectLife AI widget.
- The exact external script supplied for testing is included in index.html:
  https://api.connectlife.io/api/v1/faqs-ai/chat/widget.js (data-language=en, defer)
- The button attempts to activate a launcher created by that external widget. If the
  widget is inaccessible or exposes no discoverable launcher, the page reports that
  condition instead of showing a fake conversation.
- All original v8 routes, design, content, media and functionality are retained.

IMPORTANT: THE CHATBOT IS NOT OFFLINE
Unlike the prototype itself, the chatbot needs an internet connection and for the
remote server to allow the script to run. Some widgets only work on an authorized
hosted website (not on a file:// URL). The actual launcher/control API of this
third-party script was not provided, so the button uses its rendered native launcher
when discoverable. The widget may still need a documented public open() API to
support a custom button. No demo chatbot or substitute answers are included.

TEST RESULT (Dec 18, 2026)
In Microsoft Edge at desktop 1440 x 900 and emulated mobile 390 x 844, the
homepage button displayed and could be clicked. All eight existing routes
remained accessible, with no page JavaScript exceptions or horizontal overflow.
The hosted widget request returned HTTP 403 in this test environment; as a
result the real chatbot did NOT load or open. The button displayed an explicit
error message. With a simulated successful widget script providing a native
chat launcher, the button did activate that launcher on both viewports. A live
end-to-end test is still required wherever the hosted service is authorized.

V8 INFORMATION
ConnectLife Website v8 — updated from ConnectLife Website v7

OPENING THE PROTOTYPE
1. Extract the entire ZIP; do not try to open index.html inside the ZIP.
2. Keep index.html, this README, and the media folder together.
3. Open index.html in Microsoft Edge or Google Chrome.
   No server or internet connection is needed for the prototype pages, fonts, or videos.
   App-store links and externally hosted legal documents require internet access.

UPDATES IN VERSION 8
- Added an ASKO Pro Laundry owner page with the original five setup steps, account link, app-store links, and the original video’s hosted page link; reachable from the Professional Owners footer item and Connection Guide.
- Added a Dish Designer page using the published feature text, linked from the footer, Smart Products page and directly after the AI-Agent animation on Meet ConnectLife.
- Reworked the first homepage benefits carousel into a continuous clone-based loop: slides move forward/backward without a visible jump to the first; 7 dots represent all individual benefits.
- New pages follow v7 colors, typography, spacing, responsive cards, and support-footer styling.
- Tested Chromium at 1440 x 900 and 390 x 844, including carousel wrapping, swipe, navigation, page width and JavaScript exceptions (63 checks passed).
- The two new pages include links to the original ConnectLife videos and hosted Dish Designer download experience where those original cookie-gated/hosted assets are not available in the v7 package.

PRESERVED UPDATES FROM VERSION 7
- All five Contact us support tiles use the same envelope icon as the existing FAQ page.
- Removed About cookies and Consent choices from the footer. Other links retained.
- Made the homepage tagline smaller than the ConnectLife logo at desktop and phone sizes.
- Removed the turquoise question-mark overlay in the homepage hero.
- The homepage benefits slider has 7 cards and supports arrow and touch interaction; v8 improves the wrap to a seamless transition.

PRESERVED FROM VERSION 6
- All page text uses locally packaged Roboto font files.
- The homepage hero uses the supplied official ConnectLife_small.png wordmark.
- The four value captions and sustainability heading have been updated.
- Existing British spellings found in the prototype are now American English.
- The five Connection Guide overlays reading “Step 1” through “Step 5” are hidden/removed; the numbered instructional text is preserved.
- The four “News” help tiles have become “FAQ” links with the supplied FAQ.png symbol.
- The new FAQ page has nine expandable topics, adapted from the published FAQ at https://connectlife.io/help-support/faq (accessed December 15, 2026).
- Footer links now point directly to the five hosted legal/data pages.
- The Contact Us form and its existing test-mode behavior are unchanged from v5.

ORIGINAL VIDEOS, RETAINED FROM V5
media/scenarios.mp4           — Meet ConnectLife animated scene
media/ces2026-connectlife.mp4 — Meet ConnectLife / Google Home video
media/ai-assistant.mp4        — Meet ConnectLife AI animation
media/how-to-connect.mp4      — Connection Guide video below the steps

CONTACT FORM
To connect the existing form at a later stage, insert your Power Automate HTTP POST URL
at CONTACT_ENDPOINT inside index.html. Without it, the form validates locally in test
mode and does not send email. See Power-Automate-Contact-Flow.txt for instructions.

V8 TESTED
Chromium desktop at 1440 x 900 and mobile at 390 x 844: 63 checks passed across
all eight routes, both new pages, navigation, arrow looping, mobile touch swipe,
JavaScript exceptions and horizontal overflow. The Contact Us form remains in
local test mode unless CONTACT_ENDPOINT is configured.
