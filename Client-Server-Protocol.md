# Channels Client-Server Protocol

Clients communicate to the service using REST services.

## Identity and Authentication

Users in this network are identified based on an RSA public/private key pair.  When registering
the client sends the user's public key.  The user is then identified uniquely based on their
_address_ which is a base64-encoded representation of the last 160 bits of the public key.

All REST calls are authenticated using an RS256 signature across the _details_ portion of the 
request (transferred as a hex string).  The server can thereby confirm that the client owns the
private key corresponding to the user's public key.

## User Registration

The first service that every client must use is user registration.  This identifies the user
to the service.  No other personal identification information is provided as part of this
registration.  There is no other password, user name, handle, etc.

```json
POST /d/register-user
{
  "version": 1,
  "details": {
    "address": "GLQpApvzxpS+VFQFXn6lT0eO8Js=",
    "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADMfNfO9YhgsfZu2gXmuiBIYdRZOLVwMja\nAKkqMBAz8Us=\n-----END PUBLIC KEY-----",
    "timestamp": 1502998708997
  },
  "signature": "MEYCIQD2U2j5ZgKrknBn9WcjYUiTIWVSmtppkppos2905YqO6wIhAIqif6utaP1xiS6V2b7U81FLZBwNLWlIK2EZDU62aci2"
}

200 OK
{
  "success": true,
  "status": {
    "goLive": 1508958000000,
    "userBalance": 10,
    "networkBalance": 25192,
    "inviteCode": "51A4R5",
    "invitationsUsed": 0,
    "invitationsRemaining": 5,
    "inviterRewards": 0,
    "inviteeReward": 0
  }
}
```

`version` indicates the version of this protocol being used and is set to 1.

`address` is the hex string representation of the last 160 bits of the public key.

`publicKey` is the PEM representation of the user's public key.

`inviteCode` is optional.  If present, it is the (case-insensitive) string that was provided by another user to this user.

`timestamp` is the number of milliseconds since midnight 1/1/1970 GMT.

`signature` is the hex string representation of an RS256 signature over the UTF-8 JSON stringified representation of the `details` using the private key associated with the public key provided.

The response is JSON encoded.

`success` is true if the user registration has been completed.

`errorMessage` will be present is `success` is false, describing the problem.

`status` contains information about the current user and is consistent with what the response from requesting account status.  See below.

## IOS Device Registration

For clients running on IOS devices, to support notification, the client can register
the device with the server after getting user agreement for push notifications.

```json
POST /d/register-ios-device
{
  "version": 1,
  "details": {
    "address": "GLQpApvzxpS+VFQFXn6lT0eO8Js=",
    "deviceToken": "537sdfslag02s57",
    "timestamp": 1502998709083
  },
  "signature": "MEYCIQD_Dm_KhVEP60e3mipeGCugOyp8XTLuzNKMdqMmUklWWgIhAPAbC7OFS9GRaL2_7qjdY58oxrd-1JgKS4hYAnw5kEGS"
}

200 OK
{
  "success": true
}
```

## Account Status

The client can poll occasionally for status updates.  This same status information is returned when first registering as well.

```json
POST /d/account-status
{
  "version": 1,
  "details": {
    "address": "GLQpApvzxpS+VFQFXn6lT0eO8Js=",
    "timestamp": 1502998709108
  },
  "signature": "MEUCIQClcBS1nc1kds5-XISq9dlK3wRTZ7HVc3OB7HdWF_hz0QIgfav6nRdZjDQd71dqm0bNV_xTGKHrh9muGtNsI3RrX58"
}

200 OK
{
  "success": true,
  "status": {
    "goLive": 1508958000000,
    "userBalance": 10,
    "networkBalance": 25192,
    "inviteCode": "51A4R5",
    "invitationsUsed": 0,
    "invitationsRemaining": 5,
    "inviterRewards": 0,
    "inviteeReward": 0
  }
}
```

`goLive` is a timestamp (milliseconds since 1/1/1970 GMT) indicated the current plan for the "go live" date.  If that date has passed, the client should assume that the network is now live, but that the user is in the waiting list to join.

`userBalance` is the number of tokens waiting in the user's account when the network goes live.

`networkBalance` is the total number of tokens waiting in the network across all accounts and therefore available for distribution to content producers.

`inviteCode` is a code that the user can provide to other people to be used when they register.

`invitationsUsed` is the number of other users that have registered using this user's inviteCode.

`invitationsRemaining` is the number of times that this  user's invite code can still be used before it is exhausted.

`inviterRewards` is the total number of tokens that this user has been rewarded because of other users that have registered using this user's invite code.

`inviteeRewards` is the number of tokens that have been rewarded to this user at registrations for using an invite code provided by someone else.

## Update Identity

The user must have an identity before they will be allowed to post cards.  The identity consists of their name and a
handle (similar to a Twitter handle).  They can pick any handle (containing letter followed by letters, digits and underscores)
as long as it is unique.

```json
POST /d/update-identity
{
  "version": 1,
  "details": {
    "address": "mtgVE3tOIX0eEy2Qi63G9C1Eu8c=",
    "name": "Peter Piper",
    "handle": "ppiper",
    "timestamp": 1503013701214
  },
  "signature": "MEUCIHavOwH7Ku8Q43En85C0qznkBpLDiouQv3lL06ccCMwmAiEAuzNx_GqlWxZT5SD7di8a8-LqyK4S-7ekBTXcvPT7TS4"
}

200 OK
{
  "success": true
}
```

## Post Card

To post a new card, the client sends the text for that card and will receive back a unique ID that has been
assigned to that card.

```json
POST /d/post-card
{
  "version": 1,
  "details": {
    "address": "mtgVE3tOIX0eEy2Qi63G9C1Eu8c=",
    "text": "hello world!",
    "timestamp": 1503013701250
  },
  "signature": "MEYCIQCnozLdV9XSIwEWjwhzEg-KIMp5EnyrF4R51WfQAaThkwIhAPISEc2LBUbHkJ13q7y3Isuc0r1IPMIl0HNcRPzpi1gB"
}

200 OK
{
  "success": true,
  "cardId": "b2e3d497-9d30-4137-a1b6-3ffadb9015c4"
}
```

## Fetch Feed

The user can fetch their feed by issuing a feed request and is able to use paramters to control which part of the
feed is to be returned.

```json
POST /d/feed
{
  "version": 1,
  "details": {
    "address": "mtgVE3tOIX0eEy2Qi63G9C1Eu8c=",
    "beforeCardId": "cbcc17e6-6da1-41b3-bcce-b34a0f57f59b",
    "afterCardId": "da46c430-494b-4e4e-adbf-e1b7caec95e0",
    "maxCount": 5,
    "timestamp": 1503013701276
  },
  "signature": "MEUCIBFkAzLru--jbAzC485v-sOzYUoo-qLwPWdVvlS4iIuBAiEAwSr_qZCyNyVy0kjzvdioywFkCrM7SlOCmFdTmaRHX70"
}

200 OK
{
  "success": true,
  "cards": [
    {
      "id": "da46c430-494b-4e4e-adbf-e1b7caec95e0",
      "at": 1503013711649,
      "by": {
        "address": "mtgVE3tOIX0eEy2Qi63G9C1Eu8c=",
        "handle": "ppiper",
        "name": "Peter Piper"
      },
      "text": "Me, too!"
    },
    {
      "id": "b2e3d497-9d30-4137-a1b6-3ffadb9015c4",
      "at": 1503013701268,
      "by": {
        "address": "mtgVE3tOIX0eEy2Qi63G9C1Eu8c=",
        "handle": "jflanagan",
        "name": "Jim Flanagan"
      },
      "text": "I love this new network!"
    }
  ]
}
```

`beforeCardId` is optional.  If provided, only cards that come before this card in the feed will be returned.
If omitted, then the first card returned, if any, will be the latest card posted.

`afterCardId` is optional.  If provided, only cards that come after this card in the feed will be returned.

`maxCount` limits the number of cards returned.  In no case will more than 100 cards be returned in a single response.

The client can "page" by repeated calls, using the `id` in the last card returned in the `beforeCardId` of the next call.