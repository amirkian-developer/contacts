# Contacts CLI

A small Python address book for the terminal. It keeps contacts in a local JSON file and checks Iranian mobile number formats, email addresses and duplicate names before saving.

## Run

Python 3 is the only dependency. The program uses `json`, `os` and `re` from the standard library. The walkthrough was tested with Python 3.11.

```sh
git clone https://github.com/amirkian-developer/contacts.git
cd contacts
python Contacts.py
```

Run the command from the same directory each time. [Contacts.py](./Contacts.py) looks for `contacts.json` in the **current working directory**. The first successful change creates the file.

## Try it with a demo entry

| Input | Result |
| --- | --- |
| `1` | Start adding a contact. |
| `Demo`, `09000000000`, `demo@example.com` | Enter one value per prompt. The program saves the entry. |
| `5` | Display all entries sorted by name. |
| `6` | Exit. Run `python Contacts.py` again and select `4` to confirm persistence. |
| `2`, then `Demo` | Replace the phone and email under the same name. |
| `3`, then `Demo` | Remove the entry immediately. |

### What the validator accepts

- **Names** are dictionary keys. Duplicate checks and lookups are case-sensitive.
- **Mobile numbers** start with `09`, `+989` or `00989`, followed by nine digits. Use digits without spaces or dashes.
- **Email addresses** use a simple pattern with a two- or three-letter final suffix. Longer valid suffixes may be rejected.

Type `cancel` at a validation prompt to abandon that change.

## Storage

The demo entry has this shape on disk.

```json
{
  "Demo": {
    "phone": "09000000000",
    "email": "demo@example.com"
  }
}
```

The JSON file is plain text. Use fictional entries for demos and keep `contacts.json` out of commits. Each edit rewrites the file, so use one running instance at a time.
