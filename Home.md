Welcome to the root-nodejs wiki!

# Getting started

Create a client instance:

```javascript
const client = new Root.InsuranceAPI(APP_ID, APP_TOKEN, ENVIRONMENT)
```

`ENVIRONMENT` defaults to 'sandbox'.

# Root Insurance

## Issue a policy

1. Generate a quote
```javascript
client.createQuote({
  type:       'root_gadgets',
  model_name: 'iPhone 6s 64GB LTE'
})
```

2. Create a policy holder
```javascript
client.createPolicyHolder({
  {type: 'id', number: '6801015800084', country: 'ZA'},
  'Erlich',
  'Bachman',
  'erlich@root.co.za',
})
```

3. Create an application
```javascript
client.createApplication({
  'bf1ada91-eecb-4f47-9bfa-1258bb1e0055',
  'f4397823-db4a-4d6a-a06b-08e1a2a3172c',
  50000,
  '1234567890'
})
```

4. Issue a policy
```javascript
client.issuePolicy('bf1ada91-eecb-4f47-9bfa-1258bb1e0055')
```

5. Add beneficiaries (if applicable)
```javascript
client.addPolicyBeneficiary(
  'bf1ada91-eecb-4f47-9bfa-1258bb1e0055',
   {type: 'id', number: '8704094800082', country: 'ZA'},
  'Jared',
  'Dunn',
  100,
)
```

# Root Banking

*Coming soon...*