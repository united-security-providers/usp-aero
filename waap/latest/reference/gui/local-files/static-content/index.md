> For AI agents: this documentation is indexed at https://docs.united-security-providers.ch/usp-aero/llms.txt, and every page is available as markdown at its own address plus index.md.

# Static Content

Files that WAAP serves itself, without forwarding the request to a backend. Create a file in place,
upload a single file, or upload an archive to add several at once. "Download All" downloads all static
content as an archive.

Static content can be organized into folders. Create a folder, then create files or upload into it, and
move an item into another folder by dragging it onto that folder ("Move to root" moves it out of all
folders). A folder can be renamed or downloaded as an archive, and deleting a folder deletes everything
inside it. An uploaded archive recreates the folder structure it contains; a file is served at its
folder path and name.

## Static Content file details

Allows to view/edit a local Static Content file's details.

### Name {#name}

A label used to reference this file in other configuration screens.

- **Values:** free text; the characters `/ \ < > | : & ( ) ; * ?` are not allowed
- **Default:** none
- **Required:** yes

### Content Type {#contentType}

The MIME content type served for this file. Changing it changes how a browser treats the content.

- **Values:** `binary`, `text/plain`, `text/html`, `text/css`, `text/javascript`, `application/json`
- **Default:** `text/plain`
- **Required:** yes

### Content {#content}

The file's content, edited in place. Binary files are uploaded rather than typed.

- **Values:** free text
