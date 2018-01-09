# Checklist

## Old Form Information

- **Form URL:**
- **Handler URL:**
- **To:**
- **From:**
- **Subject:**
- **Redirect:**

### New Form information

```html
<form ... action="https://formhandlers.mercer.edu/" ... >
```

Remove unused fields below.

(But nothing will break if it's blank.)

```html
<!-- Testing -->
<input type="hidden" name="*debug" value="false">
<!-- Required -->
<input type="hidden" name="*to" value="">
<!-- Recommended -->
<input type="hidden" name="*formname" value="">
<input type="hidden" name="*redirect" value="">
<input type="hidden" name="*subject" value="">
<!-- Situational -->
<input type="hidden" name="*bcc" value="">
<input type="hidden" name="*cc" value="">
<input type="hidden" name="*honeypot" value="">
<input type="hidden" name="*replyto" value="">
```

### Tasks

- [ ] Update form action attribute
- [ ] Add hidden fields
- [ ] Verify action and hidden field values are correct
- [ ] Test
