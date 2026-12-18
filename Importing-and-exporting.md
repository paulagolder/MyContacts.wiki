# Importing and exporting

These are all in the full MyContacts window, under **Tools**.

## Bringing in contacts from Google, Apple or Outlook

MyContacts reads **vCard** files (ending in `.vcf`), which every address book can make.

1. Export your contacts from the other address book as a vCard file:
   - **Google Contacts**: open contacts.google.com, click **Export**, and choose **vCard (for iOS Contacts)**.
   - **Apple Contacts**: select the contacts, then **File › Export › Export vCard**.
   - **Outlook**: save the contacts as vCards.
2. In MyContacts, go to **Tools › Import › Import Setup**.
3. Click **Select** and choose the file. The list next to it changes to **Vcard** by itself.
4. Click **Save**, then **Test Import** to see what will come in, then **Import File**.

Some things to know:

- New contacts are named *Surname  Forename*, like the rest of MyContacts.
- If a contact is already in MyContacts, only the missing details are added. Nothing you already have is overwritten.
- Google's own groups, such as *starred*, are left out. Your other groups become tags, such as *family*.
- Photos aren't brought in.

## Sending one contact to someone

In the full window, open the contact and click **Export vCard**. Choose where to save the `.vcf` file, then attach it to an email. Most phones and address books can open it.

## Choosing which contacts

Backup, Export Contacts and Print Labels each start with the same choice:

- **All contacts**, or
- **Selection**, with a list of your tags (such as *family*), *tagged*, and *search results*. It shows how many contacts that is.

It starts at whatever you're browsing in the main window. To put together a group of your own, click **Tag** on each person as you browse, then choose *tagged* here.

## Exporting

**Tools › Export › Export Contacts** saves the contacts you choose to a file, as XML (the same as a backup), vCard, CSV (for a spreadsheet) and other formats. Choose the format in the list next to the file name, then click **Save**.


## Printing address labels

**Tools › Export › Print Labels** prints address labels for the contacts you choose, on the label sheet you choose.

For your sheet, choose **Avery L7160** or **Blick RS232117** (both 21 labels, 3 across and 7 down). Before printing a batch, print one page on plain paper and hold it against a label sheet up to the light. Each page has its template's name in small print at the top, so you can tell which one you used.

A contact with no address of its own gets the address of the group it belongs to, following groups of groups (a partner who is a member of someone who lives with their parents gets the parents' address).

### Adding a label sheet

The sheets are listed in `labelTemplates.xml`, in the `.mccontacts` folder in your home folder. To add one, copy the Avery entry, give it a new name, and change the numbers to those on the packet or the maker's website. They are in millimetres, the same ones Word (*Label Options › Details*) and LibreOffice (*Labels › Format*) ask for:

| Setting | Meaning |
|---|---|
| `ncols`, `nrows` | labels across and down |
| `topmargin`, `leftmargin` | paper edge to the first label |
| `labelwidth`, `labelheight` | the label itself |
| `hpitch`, `vpitch` | start of one label to the start of the next, including any gap |
| `toppadding`, `leftpadding` | where the address starts inside the label |
| `font` | `smallNormal` or `largeBold` |

If the packet gives only the label size, the margins usually split what's left of the A4 page equally (for 7 rows of 38.1 mm: (297 − 7 × 38.1) ÷ 2 = 15.15 mm at the top and bottom).

## Backups

Make a backup now and then, and keep it somewhere other than your computer, such as a USB stick or email.

- **Make a backup**: **Tools › Backup › Make Backup**. Choose *All contacts*, then click **BackUp**. It saves an XML file holding everything, including tags and links between contacts.
- **Restore or merge a backup**: **Tools › Backup › Import Backup**. Click **Select**, choose the backup file, and import it. This is also how to share contacts between two computers, for example family contacts from one person's MyContacts to another's.
