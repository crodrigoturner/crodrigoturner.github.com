---
layout: page
title: Contact
excerpt: "Send me a message or find me elsewhere."
nav_order: 5 
lang: en
---

<p>Write to me here. Pressing Send opens your email app with your message ready to go.</p>

<form class="contact-form" id="contact-form">
<label for="cf-name">Name</label>
<input id="cf-name" name="name" type="text" autocomplete="name" required>

<label for="cf-subject">Subject</label>
<input id="cf-subject" name="subject" type="text" required>

<label for="cf-message">Message</label>
<textarea id="cf-message" name="message" rows="7" required></textarea>

<!-- From Uiverse.io by d4niz - https://uiverse.io/d4niz/good-octopus-19
MIT License, Copyright (c) d4niz (d4niz) -->
<button class="contact-button" type="submit">Send
<span class="contact-button-icon"><svg height="24" width="24" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path d="M0 0h24v24H0z" fill="none"></path><path d="M16.172 11l-5.364-5.364 1.414-1.414L20 12l-7.778 7.778-1.414-1.414L16.172 13H4v-2z" fill="currentColor"></path></svg></span>
</button>
</form>

<script>
// the address is put together only on send, so it is not written out in the page
document.getElementById("contact-form").addEventListener("submit", function (e) {
  e.preventDefault();
  var f = e.target;
  var body = f.message.value + "\n\n— " + f.name.value;
  window.location.href = "mailto:" + "rodrigoturner.carlos" + "@" + "gmail.com" +
    "?subject=" + encodeURIComponent(f.subject.value) +
    "&body=" + encodeURIComponent(body);
});
</script>

<h3>Elsewhere</h3>

<ul class="bulleted">
<li><a href="https://bsky.app/profile/crodrigoturner.bsky.social">Bluesky</a></li>
<li><a href="https://crodrigoturner.micro.blog/">Micro.blog</a></li>
<li><a href="https://www.linkedin.com/in/crodrigoturner/">LinkedIn</a></li>
<li><a href="https://github.com/crodrigoturner">GitHub</a></li>
</ul>
