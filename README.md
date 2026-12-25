# apt-everywhere-recover

Account recovery request repository for the **apt-everywhere** forum.

- **Community Forum:** [forum.apt-everywhere.cc.cd](https://forum.apt-everywhere.cc.cd)
- **Website & Contribution Portal:** [apt-everywhere.cc.cd](https://apt-everywhere.cc.cd)
- **Main Repository:** [Ducthinh2014123/apt-everywhere](https://github.com/Ducthinh2014123/apt-everywhere)

> [!WARNING]
> **Pull Requests on GitHub are public.** If you do not want to expose your `sha256` recovery key or `favourite_answer` in a public PR, set those fields to `null` in your JSON file and email them privately to `admin@zenne-noitu.me` with your PR number in the subject.

## How to submit a recovery request

1. **Fork** this repository.
2. Create a new file inside `recover/` named:
   `recover/recover-account-<your-username>.json`
   *(Replace `<your-username>` with your exact forum username.)*
3. Paste and fill in the JSON format below (`favourite_answer` is requested; if you prefer not to post `sha256` or `favourite_answer` publicly, set them to `null` and email them to `admin@zenne-noitu.me`; `favourite_posts`, `upvoted`, and `hidden` are optional — use `null` if none):

```json
{
  "email": "user@example.com",
  "contact_email": "contact@example.com",
  "sha256": null,
  "favourite_answer": "answer to your signup security question or null",
  "favourite_posts": "title of a favorited post or null",
  "upvoted": "title of an upvoted post or null",
  "hidden": "title of a hidden post or null",
  "activity_history": "recent posts or comments you made, or null",
  "loss_reason": "how and why you lost access to your account"
}
```

> **\*Note:** Do not add, rename, or remove any keys in the JSON structure above. Modifying the JSON schema will result in immediate rejection.

4. Commit to your fork and open a **Pull Request** against `main`.
5. Keep the PR template form intact and fill in every question plus your `Account Username`, `Account Email`, and `Contact Email` at the bottom.
6. Wait for the automated check to pass. Once an admin verifies your request and marks it `done`, check your pinned **Contact Email** for your username and **one-time password**.
