Welcome to the Stripe-SCA-Implementation-React-Native wiki!
[Strong Customer Authentication (SCA),](https://stripe.com/en-in/guides/strong-customer-authentication), a rule in effect as of September 14, 2019, as part of PSD2 regulation in Europe, requires changes to how your European customers authenticate online payments. Card payments require a different user experience, namely [3D Secure](https://stripe.com/docs/payments/3d-secure), in order to meet SCA requirements. Transactions that don’t follow the new authentication guidelines may be declined by your customers’ banks.
To support SCA, you should:
Determine if your business is impacted
Decide which one of our SCA-ready products is right for your business
Make changes now to avoid declined payments
There are different wrappers for react-native, but I found tipsi-stripe very convenient and easy. If you follow my steps I will show you how you implement SCA using tipsi-stripe for client end and Node.js for server end.

# 1. Installation
npm  install --save tipsi-stripe

or

yarn add  tipsi-stripe

latest version  tipsi-stripe
### "tipsi-stripe": "^8.0.0-beta.10", 
and run npm update, it will install the latest beta version in your project.
# 2. CocoaPods (iOS)
cd ios

pod install

if you are using react-native >0.6.0 you don't need to run react-native link after running pod install, otherwise, you can check this link to for lower version.

# 3. Usage

  ### import stripe from 'tipsi-stripe'

And initialize it with the Stripe credentials that you can get from the [dashboard](https://dashboard.stripe.com/login)
. If you want to use Apple Pay you must provide your Merchant ID.
```
stripe.setOptions({
  publishableKey: 'PUBLISHABLE_KEY',
  merchantId: 'MERCHANT_ID', // Optional
  androidPayMode: 'test', // Android only
})
```
Steps you need to follow for 3D Payment.

Create Payment Method (Client-Side)

Create Payment Intent (Server Side)

Confirm Payment Intent (Client-Side)

# Create Payment Method (Client-Side)
tipsi-stripe gives you a very nice interface which you can call and it will return paymentMethod id
```
const paymentMethod = await stripe.paymentRequestWithCardForm({
  // Only iOS support this options
  smsAutofillDisabled: true,
  requiredBillingAddressFields: 'full',
  prefilledInformation: {
    billingAddress: {
      name: 'Charan Gowda',
      line1: 'Budigere',
      line2: 'Devanahalli',
      city: 'Bangalore',
      state: 'Karnataka',
      country: 'IN',
      postalCode: '562129',
      email: 'charangowda845@gmail.com',
    },
  },
});
```
This will return you id which you will use in ConfrimPaymentIntent Method.
```
{
 . . . . 
 "id":"pm_1Gmr1uEGJfmdJGJmW6QwoQsj" 
 . . ..
}
```
# Create Payment Intent (Server Side)
To create Payment Intent you need to call the server-side to get client_secret. Here is the snippets of the Node.js Firebase Functions JavaScript 

Steps for Node.js  as Server function and Deploy 
# 1. Installation
# npm install -g firebase-tools
Initialize a Firebase project

Many common tasks performed using the CLI, such as deploying to a Firebase project, require a project directory. You establish a project directory using the firebase init command. A project directory is usually the same directory as your source control root, and after running firebase init, the directory contains a firebase.json configuration file.

To initialize a new Firebase project, run the following command from within your app's directory:
 document for Setup Firebase Function /Server functions [Firebase CLI reference](https://firebase.google.com/docs/cli)

firebase init
 
 npm i stripe
```
const functions = require('firebase-functions');
const stripe=require('./node_modules/stripe')(Secretkey);

exports.completepaymentIntents= functions.https.onRequest((request, response) => {
console.log("request",request.body)
 stripe.paymentIntents.create({
        amount: request.body.amount *100,
        currency: request.body.currency,
        setup_future_usage: 'off_session',
        payment_method_types: ['card'],
        metadata: {
          order_id: '6735',
        },
          receipt_email:request.body.email,
           description:'SuccessFull' , 
   shipping: {
    name:request.body.name,
    address: {
      line1:  request.body.line1,
      postal_code:  request.body.postalCode,
      city:  request.body.city,
      state:request.body.state,
      country: request.body.country,
    }
  },
    }).then((charge) => {
           
           return response.send(charge);
        })
        .catch(err =>{
         return err;
        });
})

```

 firebase deploy --only functions

Once Payment Intent is created it will return client_secret which you will use in Confirm Payment Intent along with Payment Method Id

# Confirm Payment Intent (Client-Side)
This is the final step which will confirm your payment.

```
const confirmPaymentIntent =await stripe.confirmPaymentIntent({ 
    clientSecret:"CLIENT SECRET FROM SERVER PAYMENT INTENT ",
    paymentMethodId:"PAYMENT METHOD ID "
   payment_method: {
          method: 'POST',
          headers: {
            Accept: 'application/json',
            'Content-Type': 'application/json',
            'Authorization': 'Bearer ' +Secretkey
          },
        },
  }
```
To check 3D secure is working properly you can use [test card](https://stripe.com/docs/testing#three-ds-cards) from this link.