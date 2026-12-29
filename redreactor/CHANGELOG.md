# Changelog since 0.1.7
- Publish the image as app-redreactor (#79) 
- Correct the note on the image name

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01NpHVNRzBchnxsGjwUjWZo6 
- Publish the image as app-redreactor

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01NpHVNRzBchnxsGjwUjWZo6 
- Update the edge app to redreactor 0.1.10a632 
- Update the edge app to redreactor 0.1.10a620 
- Update the edge app to redreactor 0.1.10a619 
- Update the edge app to redreactor 0.1.10a618 
- Update the edge app to redreactor 0.1.10a617 
- Use the Mosquitto TLS port when TLS is enabled with the Supervisor broker (#78) 
- Explain what to do when the Mosquitto certificate has another name

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01NpHVNS2ndmh7D21DLmhYG5 
- Use the Mosquitto TLS port when TLS is enabled with the Supervisor broker

The Supervisor only shares the broker's plain MQTT port (1883), so turning
on TLS without setting a broker made the app start a TLS handshake on the
plain port and fail with UNEXPECTED_EOF_WHILE_READING. Use port 8883 in that
case, keep a port set by hand, and turn TLS on when the service reports ssl.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01NpHVNS2ndmh7D21DLmhYG5 
- Update the edge app to redreactor 0.1.10a616 
- Update the edge app to redreactor 0.1.10a615 
- Update the edge app to redreactor 0.1.10a614 
- Update the edge app to redreactor 0.1.10a613 
