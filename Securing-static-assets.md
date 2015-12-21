In order to secure access to static resources located in the www folder, simply put a `.secure` empty file in each directory you wish to secure.

Access to these resources through a web browser will redirect the user to either a `login.html` page located in `www` if it exists or to a generated login form.