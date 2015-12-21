Trying to access secured static resources like `html`pages, `JS` scripts, `css` files, images,... through a web browser will redirect the user to either a login.html page located in `www` if it exists or to a generated login form.

## The `login.html` page

If you wish to use your own login page, just create a `login.html` in the `www` folder. It must contain a HTML `<form>` like this one.

```HTML
<form action="login" method="POST">
        <h1>Soumission</h1>
        <p id="login-form">
          <label for="login">Login :</label>
          <input type="text" name="username" id="login" value="" placeholder="Your login" autofocus>
        </p>
        <p id="password">
          <label for="password">Mot de passe :</label>
          <input type="password" name="password" id="password" value="" placeholder="Your password">
        </p>
        <p>
          <button>Se connecter</button>
        </p>
</form>
```

You will notice the `login` value for the `<form>` action attribute. 