# Skyltöversättaren

Live camera translator for signs and handwritten notes (Arabic → Swedish/English). Every 5 seconds (or on tap) a frame is sent to Claude, which reads the text, translates it and returns pixel boxes; the translations are drawn as labels over the camera view.

- Static page, no backend. Hosted with GitHub Pages (HTTPS is required for the camera).
- Each user pastes their own Anthropic API key; it is stored only in that browser's localStorage and sent only to api.anthropic.com.
- Frames where the camera sees the same thing as last time are skipped to save cost.
