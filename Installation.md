## Prerequisites

### Node.js (0.10+)

See the [official Node.js installation documentation](https://github.com/joyent/node/wiki/Installation).

### MongoDB (2.0+)

See the [official MongoDB installation documentation](http://docs.mongodb.org/manual/installation/).

## Installation

Clone the Let's Chat repository, and install dependencies.

```
git clone https://github.com/sdelements/lets-chat.git
cd lets-chat
npm install
```

(Optional) For custom settings, copy and edit ```settings.yml.sample```:

```
cp settings.yml.sample settings.yml
```

#### Important Security Notes

See https://github.com/sdelements/lets-chat/wiki/Authentication#local-authentication for details about the default authentication settings. You will likely need to change the settings to reflect your environment.

## Upgrading

Backup both your installation, and the database.

```
git pull
npm run-script migrate
```

## Running the application

Start the application.

```
npm start
```

Party time: [http://localhost:5000](http://localhost:5000)