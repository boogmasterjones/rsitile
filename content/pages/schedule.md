---
title: "Schedule a Call | Rock Solid Tile"
description: "Book a quick call with Rock Solid Tile. We will go over your project. Then we set up your free tile estimate. You never have to hire us."
heading: "Schedule a Call About Your Free Estimate"
subheading: "Pick a time for us to call you back. We will go over your project. Then we set up your in-person estimate. We pick a time that works for both of us. Want to just call now instead?"
path: "/schedule"
---

<section class="hero page-hero">
    <div class="amb" aria-hidden="true"><i class="veins"></i><i class="sweep"></i></div>
    <div class="container">
      <div class="page-hero-inner">
        <span class="hero-eyebrow">Free · No-Obligation Estimates</span>
        <h1>Schedule a Call About Your Free Estimate</h1>
        <p class="hero-lede">Pick a time for us to call you back. We will go over your project. Then we set up your in-person estimate. We pick a time that works for both of us. Want to just call now instead?</p>
        <div class="hero-actions">
          <a class="btn btn-gold" href="tel:+19412298282">Call (941) 229-8282</a>
          <a class="btn btn-outline" href="#book">Schedule a Call</a>
        </div>
      </div>
      <div class="hero-facts" role="group" aria-label="At a glance"><div><b>30<small>+</small></b><span>Years in Business</span></div><div><b>1,000<small>+</small></b><span>Jobs Completed</span></div><div><b><span data-rv="rating">{{rating.value}}</span><small>★</small></b><span>on Google from <span data-rv="count">{{rating.count}}</span> reviews</span></div><div><b>Free</b><span>in-home estimates with a written quote</span></div></div>
    </div>
  </section>
  <section class="section section--navy" id="book">
    <div class="container">
      <div class="section-head">
        <span class="eyebrow">Schedule a Call</span>
        <h2>Schedule a Call or Request a Quote</h2>
        <p>Get started any way you like. We're happy to help. Pick a time for us to call you back. Or send your project details below. We'll get back to you to set up your free estimate.</p>
      </div>
      <div class="contact-split">
      <div class="quote-form-wrap">
        <div class="quote-form-head">
          <h3>Request A Quote Today</h3>
          <p>Fill out the form below. We'll get back to you to set up your free estimate.</p>
        </div>
        <form class="quote-form" name="quote-request" method="POST" action="/thank-you" data-netlify="true" netlify-honeypot="bot-field">
          <input type="hidden" name="form-name" value="quote-request">
          <input type="hidden" name="page" value="/schedule">
          <p class="quote-form-honeypot" aria-hidden="true">
            <label>Don't fill this out if you're human: <input name="bot-field" tabindex="-1"></label>
          </p>
          <div class="qf-step" data-step="1">
          <div class="quote-form-row">
            <div class="quote-form-field">
              <label for="qf-name">Full Name *</label>
              <input type="text" id="qf-name" name="name" placeholder="Full Name" autocomplete="name" required="">
            </div>
            <div class="quote-form-field">
              <label for="qf-phone">Phone *</label>
              <input type="tel" id="qf-phone" name="phone" placeholder="Phone" autocomplete="tel" required="">
            </div>
          </div>
          <!-- SMS consent for Rock Solid Tile's 10DLC campaign: unchecked, optional, separate from any terms, names the business and the message types, links to the policy pages. -->
          <div class="quote-form-consent">
            <input type="checkbox" id="qf-sms-consent" name="sms_consent" value="yes" aria-describedby="qf-sms-consent-legal">
            <div class="sms-copy">
              <label class="sms-plain" for="qf-sms-consent"><strong>This agreement here is just legal jargon so that we can legally contact you. It's simply to communicate.</strong> <span class="sms-teaser">By providing my phone number…</span></label>
              <details class="sms-more"><summary><span class="sms-show">read more</span><span class="sms-hide">read less</span></summary><p class="sms-legal" id="qf-sms-consent-legal">By providing my phone number and checking this box, I agree to receive SMS customer care messages from Rock Solid Tile: callback confirmations, follow-ups on my request, appointment reminders and a review request after a completed job. Message frequency may vary. Standard message and data rates may apply. Reply STOP to opt out, HELP for help. We will not share mobile information with third parties for promotional or marketing purposes. Consent is not a condition of purchase. <a href="/privacy">Privacy Policy</a> and <a href="/terms">Terms</a>.</p></details>
              <span class="sms-links"><a href="/privacy">Privacy Policy</a> <span aria-hidden="true">·</span> <a href="/terms">Terms</a></span>
            </div>
          </div>
          </div>
          <div class="qf-step" data-step="2">
          <div class="quote-form-row">
            <div class="quote-form-field">
              <label for="qf-email">Email *</label>
              <input type="email" id="qf-email" name="email" placeholder="Email" autocomplete="email" required="">
            </div>
            <div class="quote-form-field">
              <label for="qf-zip">Zip Code</label>
              <input type="text" id="qf-zip" name="zip" placeholder="Zip Code" inputmode="numeric" autocomplete="postal-code">
            </div>
          </div>
          </div>
          <div class="qf-step" data-step="3">
          <div class="quote-form-group">
            <span class="quote-form-label">Select a Service *</span>
            <div class="quote-form-options">
              <label class="quote-form-option"><input type="checkbox" name="service[]" value="Bathroom Tile Installation"> Bathroom Tile Installation</label>
              <label class="quote-form-option"><input type="checkbox" name="service[]" value="Shower Tile Installation"> Shower Tile Installation</label>
              <label class="quote-form-option"><input type="checkbox" name="service[]" value="Kitchen Tile &amp; Backsplash"> Kitchen Tile &amp; Backsplash</label>
              <label class="quote-form-option"><input type="checkbox" name="service[]" value="Floor Tile Installation"> Floor Tile Installation</label>
              <label class="quote-form-option"><input type="checkbox" name="service[]" value="Patio &amp; Lanai Tile"> Patio &amp; Lanai Tile</label>
              <label class="quote-form-option"><input type="checkbox" name="service[]" value="Other"> Other</label>
            </div>
          </div>
          </div>
          <div class="qf-step" data-step="4">
          <div class="quote-form-group">
            <span class="quote-form-label">When Would You Like This Completed?</span>
            <div class="quote-form-options">
              <label class="quote-form-option"><input type="radio" name="timing" value="Timing is flexible"> Timing is flexible</label>
              <label class="quote-form-option"><input type="radio" name="timing" value="Less than 2 months"> Less than 2 months</label>
              <label class="quote-form-option"><input type="radio" name="timing" value="More than 2 months"> More than 2 months</label>
            </div>
          </div>
          <div class="quote-form-group">
            <span class="quote-form-label">Choose The Appropriate Status For This Project</span>
            <div class="quote-form-options">
              <label class="quote-form-option"><input type="radio" name="status" value="Ready to hire"> Ready to hire</label>
              <label class="quote-form-option"><input type="radio" name="status" value="Planning &amp; budgeting"> Planning &amp; budgeting</label>
            </div>
          </div>
          <div class="quote-form-field">
            <label for="qf-details">Tell Us A Little About Your Project</label>
            <textarea id="qf-details" name="details" placeholder="Write here..."></textarea>
          </div>
          <label class="quote-form-consent" for="qf-sms-consent">
            <input type="checkbox" id="qf-sms-consent" name="sms_consent" value="yes">
            <span>By providing my phone number and checking this box, I agree to receive SMS customer care messages from Rock Solid Tile: callback confirmations, follow-ups on my request, appointment reminders and a review request after a completed job. Message frequency may vary. Standard message and data rates may apply. Reply STOP to opt out, HELP for help. We will not share mobile information with third parties for promotional or marketing purposes. Consent is not a condition of purchase. <a href="/privacy">Privacy Policy</a> and <a href="/terms">Terms</a>.</span>
          </label>
          <button type="submit" class="btn btn-primary btn-block">Submit</button>
          </div>
        </form>
      </div>
      <div class="schedule-col">
        <div class="quote-form-head">
          <h3>Schedule A Call</h3>
          <p>Pick a time in the call tool below. We'll call you back to go over your project.</p>
        </div>
        <div class="contact-grid">
          <div class="contact-card">
            <h3>Contact Rock Solid Tile</h3>
            <ul class="contact-list">
              <li>
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"></path></svg>
                <span><strong>Phone</strong><a href="tel:+19412298282">(941) 229-8282</a></span>
              </li>
              <li>
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2"></rect><path d="m2 7 10 6 10-6"></path></svg>
                <span><strong>Email</strong><a href="mailto:info@rsitile.com">info@rsitile.com</a></span>
              </li>
              <li>
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M12 21s-7-6.1-7-11a7 7 0 0 1 14 0c0 4.9-7 11-7 11z"></path><circle cx="12" cy="10" r="2.5"></circle></svg>
                <span><strong>Service Area</strong>Charlotte, Sarasota, Lee, and Manatee Counties</span>
              </li>
              <li>
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M12 2 4 5v6c0 5.25 3.4 9.74 8 11 4.6-1.26 8-5.75 8-11V5l-8-3z"></path></svg>
                <span><strong>Licensed &amp; Insured</strong>Free estimates on every project</span>
              </li>
            </ul>
            <a class="btn btn-gold btn-block" href="tel:+19412298282">Call (941) 229-8282</a>
          </div>
          <div class="calendly-embed">
            <!-- Calendly inline widget begin -->
            <div class="calendly-inline-widget" data-url="https://calendly.com/rsitile-info/30min?hide_event_type_details=1&amp;hide_gdpr_banner=1" style="min-width:320px;height:700px;"></div>
            <!-- Calendly inline widget end -->
            <noscript><p><a href="https://calendly.com/rsitile-info/30min">Open the call scheduler</a> to pick a time.</p></noscript>
          </div>
        </div>
      </div>
      </div>
    </div>
  </section>
