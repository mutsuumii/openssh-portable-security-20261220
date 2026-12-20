# Security audit: openssh/openssh-portable

Date: 2026-12-20 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 289 issue(s): 18 critical, 271 high.

## Findings

### 1. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/fuzz-harness/sshsigopt_fuzz.cc` line 24

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(cp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 2. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/fuzz-harness/sshsigopt_fuzz.cc` line 25

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshsigopt_free(opts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 3. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/misc/fuzz-harness/sshsigopt_fuzz.cc` line 13

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
char *cp = (char *)malloc(size + 1);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 4. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 90

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(pkbuf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 5. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 121

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(skbuf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 6. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 180

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(pkbuf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 7. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 182

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EC_KEY_free(ec);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 8. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 183

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EVP_PKEY_free(pkey);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 9. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 240

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(skbuf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 10. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 242

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(exponent);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 11. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 243

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EC_KEY_free(ec);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 12. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 283

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EC_KEY_free(ec);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 13. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 284

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EVP_PKEY_free(pkey);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 14. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 321

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EC_KEY_free(ec_to);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 15. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 322

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EVP_PKEY_free(pkey);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 16. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 408

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(m_prime);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 17. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 412

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ECDSA_SIG_free(esig);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 18. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 413

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(csig);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 19. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 414

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(b);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 20. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 511

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(m_prime);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 21. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 513

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ECDSA_SIG_free(esig);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 22. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 514

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(sig_r);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 23. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 515

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(sig_s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 24. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 516

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(sigbuf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 25. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 517

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(b);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 26. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-mldsa-ecdsa.c` line 518

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ktype);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 27. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/setenv.c` line 114

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
P = (char **)realloc(lastenv, sizeof(char *) * (cnt + 2));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 28. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/setenv.c` line 173

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
P = (char **)realloc(lastenv, sizeof(char *) * (cnt + 2));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 29. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/xcrypt.c` line 156

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
return pw_password == NULL ? NULL : xstrdup(pw_password);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 30. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/xcrypt.c` line 170

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
return pw_password == NULL ? NULL : xstrdup(pw_password);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 31. [CRITICAL] Format string vulnerability

**CWE-134** | `ssherr-libcrypto.c` line 46

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(buf, sizeof(buf), "error in libcrypto: %s",
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 32. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-ed25519.c` line 221

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(b);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 33. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-ed25519.c` line 271

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(b);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 34. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-ed25519.c` line 272

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ktype);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 35. [HIGH] Use-after-free pattern

**CWE-416** | `openbsd-compat/getrrsetbyname.c` line 382

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(rrset);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 36. [HIGH] Use-after-free pattern

**CWE-416** | `openbsd-compat/getrrsetbyname.c` line 603

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 37. [HIGH] Use-after-free pattern

**CWE-416** | `openbsd-compat/getrrsetbyname.c` line 617

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 38. [HIGH] Use-after-free pattern

**CWE-416** | `openbsd-compat/getrrsetbyname.c` line 632

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 39. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 269

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
rrset = calloc(1, sizeof(struct rrsetinfo));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 40. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 286

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
rrset->rri_name = strdup(response->answer->name);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 41. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 308

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
rrset->rri_sigs = calloc(rrset->rri_nsigs, sizeof(struct rdatainfo));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 42. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 332

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
rdata->rdi_data   = malloc(rr->size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 43. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 398

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
resp = calloc(1, sizeof(*resp));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 44. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 476

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
curr = calloc(1, sizeof(struct dns_query));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 45. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 491

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
curr->name = strdup(name);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 46. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 536

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
curr = calloc(1, sizeof(struct dns_rr));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 47. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/getrrsetbyname.c` line 551

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
curr->name = strdup(name);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 48. [HIGH] Missing NULL check after allocation

**CWE-476** | `gss-serv.c` line 266

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
name->value = xmalloc(name->length+1);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 49. [HIGH] Use-after-free pattern

**CWE-416** | `kexgexs.c` line 212

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(dh_client_pub);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 50. [HIGH] Use-after-free pattern

**CWE-416** | `kexgexs.c` line 213

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(shared_secret);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 51. [HIGH] Use-after-free pattern

**CWE-416** | `kexgexs.c` line 214

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(server_host_key_blob);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 52. [HIGH] Use-after-free pattern

**CWE-416** | `kexgexs.c` line 215

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(hash_input);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 53. [HIGH] Use-after-free pattern

**CWE-416** | `kexgexs.c` line 216

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(signature);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 54. [HIGH] Use-after-free pattern

**CWE-416** | `gss-serv-krb5.c` line 118

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(path);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 55. [HIGH] Missing NULL check after allocation

**CWE-476** | `gss-serv-krb5.c` line 229

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
client->store.filename = xstrdup(krb5_cc_get_name(krb_context, ccache));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 56. [HIGH] Missing NULL check after allocation

**CWE-476** | `gss-serv-krb5.c` line 232

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
client->store.envval = xmalloc(len);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 57. [HIGH] Missing NULL check after allocation

**CWE-476** | `sandbox-null.c` line 50

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
box = xcalloc(1, sizeof(*box));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 58. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/sshbuf/test_sshbuf_fuzz.c` line 106

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(p1);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 59. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/sshbuf/test_sshbuf_fuzz.c` line 127

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(p1);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 60. [HIGH] Use-after-free pattern

**CWE-416** | `dh.c` line 192

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(line);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 61. [HIGH] Use-after-free pattern

**CWE-416** | `dh.c` line 220

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(line);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 62. [HIGH] Use-after-free pattern

**CWE-416** | `dh.c` line 260

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(tmp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 63. [HIGH] Use-after-free pattern

**CWE-416** | `dh.c` line 264

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(tmp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 64. [HIGH] Use-after-free pattern

**CWE-416** | `dh.c` line 326

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
DH_free(dh);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 65. [HIGH] Use-after-free pattern

**CWE-416** | `dh.c` line 327

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(dh_p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 66. [HIGH] Use-after-free pattern

**CWE-416** | `dh.c` line 328

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(dh_g);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 67. [HIGH] Use-after-free pattern

**CWE-416** | `dh.c` line 344

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
DH_free(dh);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 68. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/crypto/tests.c` line 78

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(k);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 69. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/crypto/tests.c` line 100

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(tmp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 70. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/crypto/tests.c` line 93

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_PTR_NE(ret = malloc(end_off + 1), NULL);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 71. [HIGH] Use-after-free pattern

**CWE-416** | `openbsd-compat/freezero.c` line 30

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ptr);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 72. [HIGH] Use-after-free pattern

**CWE-416** | `kexmlkem768x25519.c` line 79

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 73. [HIGH] Use-after-free pattern

**CWE-416** | `kexmlkem768x25519.c` line 170

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(server_blob);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 74. [HIGH] Use-after-free pattern

**CWE-416** | `kexmlkem768x25519.c` line 171

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 75. [HIGH] Use-after-free pattern

**CWE-416** | `kexmlkem768x25519.c` line 237

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 76. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/misc/test_strdelim.c` line 30

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
#define DONE_STRING()	free(orig)
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 77. [CRITICAL] Format string vulnerability

**CWE-134** | `audit-bsm.c` line 336

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
(void) snprintf(textbuf, sizeof (textbuf),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 78. [CRITICAL] Format string vulnerability

**CWE-134** | `audit-bsm.c` line 341

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
(void) snprintf(textbuf, sizeof (textbuf),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 79. [CRITICAL] Format string vulnerability

**CWE-134** | `audit-bsm.c` line 408

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(textbuf, sizeof(textbuf),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 80. [CRITICAL] Format string vulnerability

**CWE-134** | `audit-bsm.c` line 419

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(textbuf, sizeof(textbuf),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 81. [CRITICAL] Format string vulnerability

**CWE-134** | `audit-bsm.c` line 434

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(textbuf, sizeof(textbuf),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 82. [CRITICAL] Format string vulnerability

**CWE-134** | `progressmeter.c` line 231

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
asmprintf(&obuf, INT_MAX, &cols, " %s", buf);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 83. [HIGH] Use-after-free pattern

**CWE-416** | `progressmeter.c` line 236

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 84. [HIGH] Use-after-free pattern

**CWE-416** | `progressmeter.c` line 237

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(obuf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 85. [HIGH] Integer overflow in size calculation

**CWE-190** | `hostfile.c` line 96

Arithmetic in allocator argument can overflow to a small value, causing under-allocation and subsequent heap overflow.

```
b64salt = xmalloc(1 + b64len);
```

**Fix:** Validate sizes before arithmetic. Use calloc(n, size) for n*size. Check: if (n > SIZE_MAX / size) abort().
---

### 86. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 101

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(b64salt);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 87. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 141

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ssh_hmac_free(ctx);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 88. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 448

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(lhost);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 89. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 460

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(hashed_host);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 90. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 461

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(lhost);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 91. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 494

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(entry);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 92. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 533

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(dotsshdir);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 93. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 722

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(fp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 94. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 769

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(temp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 95. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 770

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(back);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 96. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 771

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(fp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 97. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 799

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(lhost);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 98. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 804

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(hashed_host);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 99. [HIGH] Use-after-free pattern

**CWE-416** | `hostfile.c` line 985

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(line);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 100. [HIGH] Missing NULL check after allocation

**CWE-476** | `hostfile.c` line 96

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
b64salt = xmalloc(1 + b64len);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 101. [HIGH] Missing NULL check after allocation

**CWE-476** | `hostfile.c` line 217

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
struct hostkeys *ret = xcalloc(1, sizeof(*ret));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 102. [HIGH] Missing NULL check after allocation

**CWE-476** | `hostfile.c` line 251

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
hostkeys->entries[hostkeys->num_entries].host = xstrdup(ctx->host);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 103. [HIGH] Missing NULL check after allocation

**CWE-476** | `hostfile.c` line 252

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
hostkeys->entries[hostkeys->num_entries].file = xstrdup(l->path);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 104. [HIGH] Missing NULL check after allocation

**CWE-476** | `hostfile.c` line 442

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
lhost = xstrdup(host);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 105. [HIGH] Missing NULL check after allocation

**CWE-476** | `hostfile.c` line 796

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
lhost = xstrdup(host);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 106. [HIGH] Missing NULL check after allocation

**CWE-476** | `hostfile.c` line 836

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
lineinfo.line = xstrdup(line);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 107. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/fuzz-harness/pubkey_fuzz.cc` line 13

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
if (r == 0) sshkey_free(k);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 108. [HIGH] Use-after-free pattern

**CWE-416** | `digest-libc.c` line 181

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ret);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 109. [HIGH] Use-after-free pattern

**CWE-416** | `digest-libc.c` line 258

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ssh_digest_free(ctx);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 110. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/fuzz-harness/privkey_fuzz.cc` line 15

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshkey_free(k);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 111. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/fuzz-harness/privkey_fuzz.cc` line 16

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(b);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 112. [CRITICAL] Format string vulnerability

**CWE-134** | `utf8.c` line 128

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
vasnmprintf(char **str, size_t maxsz, int *wp, const char *fmt, va_list ap)
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 113. [CRITICAL] Format string vulnerability

**CWE-134** | `utf8.c` line 266

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snmprintf(char *str, size_t sz, int *wp, const char *fmt, ...)
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 114. [CRITICAL] Format string vulnerability

**CWE-134** | `utf8.c` line 303

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
vfmprintf(FILE *stream, const char *fmt, va_list ap)
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 115. [CRITICAL] Format string vulnerability

**CWE-134** | `utf8.c` line 308

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
if ((ret = vasnmprintf(&str, INT_MAX, NULL, fmt, ap)) < 0) {
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 116. [CRITICAL] Format string vulnerability

**CWE-134** | `utf8.c` line 319

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
fmprintf(FILE *stream, const char *fmt, ...)
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 117. [CRITICAL] Format string vulnerability

**CWE-134** | `utf8.c` line 325

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
ret = vfmprintf(stream, fmt, ap);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 118. [HIGH] Use-after-free pattern

**CWE-416** | `utf8.c` line 148

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(src);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 119. [HIGH] Use-after-free pattern

**CWE-416** | `utf8.c` line 235

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(src);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 120. [HIGH] Use-after-free pattern

**CWE-416** | `utf8.c` line 277

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(cp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 121. [HIGH] Use-after-free pattern

**CWE-416** | `utf8.c` line 309

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(str);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 122. [HIGH] Use-after-free pattern

**CWE-416** | `utf8.c` line 314

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(str);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 123. [HIGH] Integer overflow in size calculation

**CWE-190** | `match.c` line 95

Arithmetic in allocator argument can overflow to a small value, causing under-allocation and subsequent heap overflow.

```
states = xcalloc(M + 1, sizeof(*states));
```

**Fix:** Validate sizes before arithmetic. Use calloc(n, size) for n*size. Check: if (n > SIZE_MAX / size) abort().
---

### 124. [HIGH] Integer overflow in size calculation

**CWE-190** | `match.c` line 96

Arithmetic in allocator argument can overflow to a small value, causing under-allocation and subsequent heap overflow.

```
next_states = xcalloc(M + 1, sizeof(*next_states));
```

**Fix:** Validate sizes before arithmetic. Use calloc(n, size) for n*size. Check: if (n > SIZE_MAX / size) abort().
---

### 125. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 150

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(states);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 126. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 151

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(next_states);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 127. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 241

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(hostcopy);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 128. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 283

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(orig);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 129. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 284

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(hostpat);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 130. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 345

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(pat);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 131. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 383

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(c);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 132. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 384

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 133. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 391

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(c);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 134. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 392

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 135. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 413

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(orig_prop);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 136. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 414

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(fix_prop);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 137. [HIGH] Use-after-free pattern

**CWE-416** | `match.c` line 428

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(orig_prop);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 138. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 95

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
states = xcalloc(M + 1, sizeof(*states));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 139. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 96

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
next_states = xcalloc(M + 1, sizeof(*next_states));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 140. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 236

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
char *hostcopy = xstrdup(host);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 141. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 265

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
hostpat = xcalloc(1, len);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 142. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 266

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
tmp = orig = xstrdup(pattern);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 143. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 339

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
pat = xstrdup(pattern);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 144. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 363

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
c = cp = xstrdup(client);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 145. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 364

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
s = sp = xstrdup(server);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 146. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 379

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ret = xstrdup(p);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 147. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 407

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
char *fix_prop = malloc(len);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 148. [HIGH] Missing NULL check after allocation

**CWE-476** | `match.c` line 408

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
char *orig_prop = strdup(proposal);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 149. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 174

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BIO_free(bio);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 150. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 175

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EC_KEY_free(key);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 151. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 292

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(response);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 152. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 424

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EVP_MD_CTX_free(mdctx);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 153. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 425

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ECDSA_SIG_free(sig);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 154. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 432

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BIO_free(bio);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 155. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 433

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EC_KEY_free(ec);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 156. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 434

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
EVP_PKEY_free(pk);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 157. [HIGH] Use-after-free pattern

**CWE-416** | `regress/misc/sk-dummy/sk-dummy.c` line 570

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(response);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 158. [HIGH] Use-after-free pattern

**CWE-416** | `kexdh.c` line 108

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_clear_free(shared_secret);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 159. [HIGH] Use-after-free pattern

**CWE-416** | `kexdh.c` line 136

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 160. [HIGH] Use-after-free pattern

**CWE-416** | `kexdh.c` line 168

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(server_blob);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 161. [HIGH] Use-after-free pattern

**CWE-416** | `kexdh.c` line 195

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
BN_free(dh_pub);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 162. [HIGH] Use-after-free pattern

**CWE-416** | `kexdh.c` line 198

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 163. [CRITICAL] Format string vulnerability

**CWE-134** | `ssh-keyscan.c` line 537

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
n = snprintf(buf, sizeof buf, "SSH-%d.%d-OpenSSH-keyscan\r\n",
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 164. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 344

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(hashed);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 165. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 345

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(hostport);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 166. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 363

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ohosts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 167. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 434

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(namebase);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 168. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 491

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
confree(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 169. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 511

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
confree(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 170. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 518

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
confree(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 171. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 541

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
confree(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 172. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 546

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
confree(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 173. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 589

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
confree(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 174. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 613

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
confree(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 175. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 665

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
confree(i);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 176. [HIGH] Use-after-free pattern

**CWE-416** | `ssh-keyscan.c` line 930

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(line);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 177. [HIGH] Missing NULL check after allocation

**CWE-476** | `ssh-keyscan.c` line 360

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ohosts = hosts = xstrdup(hosts);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 178. [HIGH] Missing NULL check after allocation

**CWE-476** | `ssh-keyscan.c` line 429

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
namebase = namelist = xstrdup(iname);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 179. [HIGH] Missing NULL check after allocation

**CWE-476** | `ssh-keyscan.c` line 450

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
fdcon[s].c_output_name = xstrdup(oname);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 180. [HIGH] Missing NULL check after allocation

**CWE-476** | `ssh-keyscan.c` line 886

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
fdcon = xcalloc(maxfd, sizeof(con));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 181. [HIGH] Missing NULL check after allocation

**CWE-476** | `ssh-keyscan.c` line 887

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
read_wait = xcalloc(maxfd, sizeof(struct pollfd));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 182. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 132

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(banner);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 183. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 166

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(banner);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 184. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 222

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(service);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 185. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 367

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(service);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 186. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 368

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(user);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 187. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 369

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(method);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 188. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 476

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(methods);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 189. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 529

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(b);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 190. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 664

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(omethods);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 191. [HIGH] Use-after-free pattern

**CWE-416** | `auth2.c` line 773

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(fp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 192. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth2.c` line 127

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
banner = xmalloc(len + 1);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 193. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth2.c` line 233

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
u_char *hash = xmalloc(len);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 194. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth2.c` line 312

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
authctxt->user = xstrdup(user);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 195. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth2.c` line 313

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
authctxt->service = xstrdup(service);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 196. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth2.c` line 606

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
xstrdup(options.auth_methods[i]);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 197. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth2.c` line 663

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
*methods = xstrdup(p);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 198. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/servconf/tests.c` line 201

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 199. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/servconf/tests.c` line 218

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 200. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/servconf/tests.c` line 236

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 201. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/servconf/tests.c` line 255

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 202. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/servconf/tests.c` line 276

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 203. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/servconf/tests.c` line 289

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 204. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/servconf/tests.c` line 313

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(buf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 205. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/servconf/tests.c` line 46

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
*dst = s == NULL ? NULL : xstrdup(s);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 206. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/servconf/tests.c` line 52

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
return xcalloc(n, sizeof(char *));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 207. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 81

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ocp);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 208. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 145

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(opts); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 209. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 153

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(expected); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 210. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 154

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(opts); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 211. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 298

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(expected); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 212. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 299

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(opts); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 213. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 300

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshkey_free(cert); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 214. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 367

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshkey_free(cert); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 215. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 405

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(expected); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 216. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 406

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(merge_opts); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 217. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 407

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(key_opts); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 218. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 408

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(cert_opts); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 219. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 409

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshkey_free(cert); \
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 220. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 582

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(expected);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 221. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 583

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(merge_opts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 222. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 584

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(key_opts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 223. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 585

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(cert_opts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 224. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 597

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(merge_opts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 225. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 600

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(expected);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 226. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 601

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(merge_opts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 227. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 602

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(key_opts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 228. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/authopt/tests.c` line 603

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshauthopt_free(cert_opts);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 229. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 72

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ocp = cp = strdup(s);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 230. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 77

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
cp2 = strdup(cp2);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 231. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 235

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->var = strdup(val); \
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 232. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 240

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->var = strdup(val); \
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 233. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 345

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->force_command = strdup("foo");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 234. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 354

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->required_from_host_cert = strdup("127.0.0.1/32,::1/128");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 235. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 488

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->required_from_host_cert = strdup("127.0.0.1/32,::1/128");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 236. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 490

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->required_from_host_keys = strdup("127.0.0.1");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 237. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 502

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->required_from_host_keys = strdup("127.0.0.1");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 238. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 509

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->required_from_host_cert = strdup("127.0.0.1/32,::1/128");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 239. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 516

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->force_command = strdup("foo");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 240. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 528

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->force_command = strdup("bar");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 241. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/authopt/tests.c` line 535

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
expected->force_command = strdup("foo");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 242. [CRITICAL] Format string vulnerability

**CWE-134** | `regress/unittests/kex/test_kex.c` line 201

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(name, sizeof(name), "generate %s", kex);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 243. [CRITICAL] Format string vulnerability

**CWE-134** | `regress/unittests/kex/test_kex.c` line 205

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(name, sizeof(name), "KEX %s", kex);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 244. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_kex.c` line 155

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshbuf_free(state);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 245. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_kex.c` line 184

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshkey_free(public);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 246. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_kex.c` line 186

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshkey_free(private);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 247. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_kex.c` line 187

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ssh_free(client);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 248. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_kex.c` line 188

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ssh_free(server);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 249. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_kex.c` line 189

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ssh_free(server2);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 250. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_kex.c` line 190

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(keyname);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 251. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_kex.c` line 214

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
sshkey_free(key);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 252. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/kex/test_kex.c` line 113

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
keyname = strdup(sshkey_ssh_name(private));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 253. [CRITICAL] Format string vulnerability

**CWE-134** | `openbsd-compat/regress/snprintftest.c` line 37

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
int x_snprintf(char *str, size_t count, const char *fmt, ...)
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 254. [CRITICAL] Format string vulnerability

**CWE-134** | `openbsd-compat/regress/snprintftest.c` line 43

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
ret = vsnprintf(str, count, fmt, ap);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 255. [HIGH] Use-after-free pattern

**CWE-416** | `openbsd-compat/regress/snprintftest.c` line 84

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(src);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 256. [HIGH] Use-after-free pattern

**CWE-416** | `openbsd-compat/port-uw.c` line 69

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(pw_password);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 257. [HIGH] Missing NULL check after allocation

**CWE-476** | `openbsd-compat/port-uw.c` line 62

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
shadow_pw(pw) : xstrdup(pw->pw_passwd);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 258. [HIGH] Integer overflow in size calculation

**CWE-190** | `auth-bsdauth.c` line 88

Arithmetic in allocator argument can overflow to a small value, causing under-allocation and subsequent heap overflow.

```
*prompts = xcalloc(*numprompts, sizeof(char *));
```

**Fix:** Validate sizes before arithmetic. Use calloc(n, size) for n*size. Check: if (n > SIZE_MAX / size) abort().
---

### 259. [HIGH] Integer overflow in size calculation

**CWE-190** | `auth-bsdauth.c` line 89

Arithmetic in allocator argument can overflow to a small value, causing under-allocation and subsequent heap overflow.

```
*echo_on = xcalloc(*numprompts, sizeof(u_int));
```

**Fix:** Validate sizes before arithmetic. Use calloc(n, size) for n*size. Check: if (n > SIZE_MAX / size) abort().
---

### 260. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth-bsdauth.c` line 85

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
*name = xstrdup("");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 261. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth-bsdauth.c` line 86

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
*infotxt = xstrdup("");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 262. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth-bsdauth.c` line 88

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
*prompts = xcalloc(*numprompts, sizeof(char *));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 263. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth-bsdauth.c` line 89

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
*echo_on = xcalloc(*numprompts, sizeof(u_int));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 264. [HIGH] Missing NULL check after allocation

**CWE-476** | `auth-bsdauth.c` line 90

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
(*prompts)[0] = xstrdup(challenge);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 265. [HIGH] Use-after-free pattern

**CWE-416** | `auth2-gss.c` line 92

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(doid);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 266. [HIGH] Use-after-free pattern

**CWE-416** | `auth2-gss.c` line 106

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(doid);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 267. [HIGH] Use-after-free pattern

**CWE-416** | `auth2-gss.c` line 112

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(doid);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 268. [HIGH] Use-after-free pattern

**CWE-416** | `auth2-gss.c` line 120

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(doid);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 269. [HIGH] Use-after-free pattern

**CWE-416** | `auth2-gss.c` line 133

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(doid);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 270. [HIGH] Use-after-free pattern

**CWE-416** | `auth2-gss.c` line 168

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 271. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 62

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(result);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 272. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 68

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(result); free(in); free(out);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 273. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 74

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(result); free(in); free(out);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 274. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 83

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(result); free(in); free(out);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 275. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 120

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(kexalgs);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 276. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 121

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ciphers);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 277. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 122

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(macs);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 278. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 123

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(hkalgs);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 279. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 153

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 280. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 156

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 281. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 159

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 282. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 162

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 283. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 167

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 284. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 170

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 285. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 179

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 286. [HIGH] Use-after-free pattern

**CWE-416** | `regress/unittests/kex/test_proposal.c` line 186

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(s);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 287. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/kex/test_proposal.c` line 78

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
out = xstrdup("a,b");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 288. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/kex/test_proposal.c` line 174

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
s = xstrdup("+,sntrup761x25519-sha512@openssh.com");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 289. [HIGH] Missing NULL check after allocation

**CWE-476** | `regress/unittests/kex/test_proposal.c` line 180

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
s = xstrdup("^,sntrup761x25519-sha512@openssh.com");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---
