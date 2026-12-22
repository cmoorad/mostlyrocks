---
layout: page
title: Contact
description: Have a question or something to share? Did you notice a typo or error? Send me a note.
permalink: /contact/
nav: false
_styles: |
  .contact-form {
    max-width: 36rem;
  }

  .contact-form .form-control,
  .contact-form .btn {
    background-color: var(--global-bg-color);
    color: var(--global-text-color);
    border-color: var(--global-text-color-light);
  }

  .contact-form .btn {
    border: 2px solid var(--global-theme-color);
    border-radius: 8px;
    color: var(--global-theme-color);
    padding: 0.5rem 1.5rem;
    transition: background-color 0.15s ease, color 0.15s ease;
  }

  .contact-form .btn:hover,
  .contact-form .btn:focus-visible {
    background-color: var(--global-theme-color);
    color: var(--global-hover-text-color);
  }

  .contact-form .btn:disabled {
    opacity: 0.6;
    cursor: wait;
  }

  .contact-status {
    margin-top: 1rem;
  }

  .contact-status.error {
    color: #d9534f;
  }

  .contact-form .form-control:focus,
  .contact-form .btn:focus {
    outline: 2px solid var(--global-theme-color);
    outline-offset: 2px;
    box-shadow: none;
  }
---

<form class="contact-form" action="https://formspree.io/f/mrpkoplr" method="post" aria-describedby="contact-required">
  <div class="form-group">
    <label for="contact-name">Name*</label>
    <input class="form-control" id="contact-name" name="name" type="text" autocomplete="name" required>
  </div>
  <div class="form-group">
    <label for="contact-email">Email*</label>
    <input class="form-control" id="contact-email" name="email" type="email" autocomplete="email" required>
  </div>
  <div class="form-group">
    <label for="contact-message">Message*</label>
    <textarea class="form-control" id="contact-message" name="message" rows="6" required></textarea>
  </div>
  <button class="btn" type="submit">Send message</button>
  <p class="contact-status" role="status" aria-live="polite" hidden></p>
</form>

<script>
  (function () {
    var form = document.querySelector(".contact-form");
    var button = form.querySelector("button[type=submit]");
    var status = form.querySelector(".contact-status");

    function showStatus(text, isError) {
      status.textContent = text;
      status.classList.toggle("error", isError);
      status.hidden = false;
    }

    // Submit in the background so visitors stay on the site instead of Formspree's thank-you page.
    form.addEventListener("submit", function (event) {
      event.preventDefault();
      button.disabled = true;
      status.hidden = true;

      fetch(form.action, {
        method: "POST",
        body: new FormData(form),
        headers: { Accept: "application/json" },
      })
        .then(function (response) {
          if (!response.ok) throw new Error("Request failed");
          form.reset();
          showStatus("Thanks! Your message has been sent.", false);
        })
        .catch(function () {
          showStatus("Sorry, something went wrong. Please try again in a moment.", true);
        })
        .finally(function () {
          button.disabled = false;
        });
    });
  })();
</script>
