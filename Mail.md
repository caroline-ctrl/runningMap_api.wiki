# Mail
Pour l'envoie de mail, il faut installer :    
`
npm install nodemailer
`     

Pour dans le controller, il faut configurer l'envoie du mail :    
```js
const transporter = nodeMailer.createTransport({
   host: "smtp.gmail.com",
   auth: {
       user: 'your_address',
       pass: 'your_password'
    },
    tls: {
       rejectUnauthorized: false
    }
});

const mailOption = {
    from: "your_address",
    to: "address_user",
    subject: "Mot de passe oublié",
    html: 'Bonjour,<br> Voici le code a renseigner <b>' + securityCode + '</b>'
};
```

Le securityCode correspond a un code aléatoire envoyé par mail au user, celui-ci est enregistré en bdd. Le user doit le renseigner dans la boite de dialogue et il est comparé a celui présent en bdd.