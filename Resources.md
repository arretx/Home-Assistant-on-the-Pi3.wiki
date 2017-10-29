# Home Assistant on Raspberry Pi3 - Resources to help with configuration and installation.

(Note:  All notes in this wiki currently address a Mac OSX environment.)

## Modipy - Local Host Audio
Notes for configuring and enabling audio on the host device.

[Bestlibre Repo](https://github.com/bestlibre/hassio-addons):  Hass.io Add-ons. [README.md](https://github.com/bestlibre/hassio-addons/blob/master/mopidy/README.md)

### Copy the REPO link into the Add-On Repositories
Once you do this, you'll be able to install one of the add-ons that have been created here by [bestlibre](https://github.com/bestlibre/)

## 1. SSH Setup Instructions

- Open Home Assistant (http://hassio.local.8123)
- Click the Hass.io link in the left menu.  You could also go directly to [this](http://hassio.local:8123/hassio/store/core_ssh) link.
- Find and click SSH Server if you didn't click [this](http://hassio.local:8123/hassio/store/core_ssh).
- Click the Install button.
- Open [this](https://home-assistant.io/addons/ssh/) link in a new tab so you have it for reference.

### Log of Actions

- According to the site, I have to include an SSH key or use a less secure password.  

**Generating a new SSH key and adding it to the ssh-agent**

- Open Terminal from Alfred or Spotlight search in OSX.  
- Type `ssh-keygen -t rsa -b 4096 -C "email@domain.com"` press enter.
- Press enter again to confirm and accept the default file location.
- Press enter again at the secure passphrase prompt.
- Type `cd .ssh` to change to the .ssh folder.
- Type `nano rsa_id.pub` to open the key.  
- Copy the entire key and paste it into the Options settings in Hass.io on the SSH page, **in quotes**.
- Click the Save link in Home Assistant.
- Start the SSH Add-on by clicking the Start link in HA.
- Refresh the Log in Home Assistant on the SSH Page.

It's important to remember that there is a public and a private key that need to be generated, and to ensure there's no problem with the public key, copying it from within Atom will prevent the problem of truncated or cut off key strings when copying from other text editors or nano.

## 2.  Setup Mosquitto as MQTT Broker

The settings below need to be created.  Put a user name and password in and then attach this to the options in the Mosquitto add-on in HA.

`{
  "plain": true,
  "ssl": false,
  "anonymous": true,
  "logins": [
    {"username": "testuser", "password": "mypw"}
  ],
  "customize": {
    "active": false,
    "folder": "mosquitto"
  }
}`

### configuration.yaml needs to contain the following:
    mqtt:  
    ...broker: core-mosquitto


## 3.  Setup DuckDNS on HASS.io

1. Navigate to Hass.io and click Hass.io on the left menu.
2. Change "Lets Encrypt" "accept_terms" to "true"
3. Next to "token" : "add your DuckDNS token that you got from duckdns.org" in quotes.
4. Replace Domains "null" with the address of your domain. "my-domain.duckdns.org"
5. Save your settings and then click Start to start the DuckDNS service.

In the Configuration.yaml file:

`http:  
  base_url: https://my-domain.duckdns.org:8123  
  ssl_certificate: /ssl/fullchain.pem  
  ssl_key: /ssl/privkey.pem`  
