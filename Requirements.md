## Requirements

### Tested Operating Systems

The `python-jamf` module has been tested on macOS 10.14, macOS 10.15, macOS 11, and CentOS 7.

### Python

The `python-jamf` module requires `python3`, `keyring`, and the `requests` libraries. But if you install `python-jamf` module using `pip` (Python Package Index), the package installer for Python, these requirements will be automatically installed.

#### Keychain Support via keyring

To improve security with storing credentials used with the `python-jamf` module, we have deprecated the use of a property list file for storing configuration information and have migrated to use the Python `keyring` library, which provides an easy way to access the system `keyring` service from python. It can be used with the macOS Keychain and Linux KWallet.

A keychain is an encrypted container that securely stores your account names and passwords for your Mac, apps, servers, and websites, and confidential information, such as credit card numbers or bank account PIN numbers. In reference to `python-jamf` module it will securely store your Jamf Pro server URL, API user account name, and password on the Mac system you are using the module.

[[images/keychain_item_attributes_example.png]]

#### Verify Version

Please make sure you have `python3` running using one of the following commands:

```bash
python --version
```

or

```bash
python3 --version
```

<a name="QuickStart"></a>
### Quick Start
For those that want to try `python-jamf` quickly here are some general steps:

 - Install Module & Requirements: `pip3 install python-jamf --user`
 - Create an Jamf Pro API User
 - Enter hostname, username, and password
 - Test: `conf-python-jamf -t`

 For more details on the steps see below...

<a name="Installation"></a>
### Installation

In the past, Apple has always pre-installed Python 2 with macOS. And still did come with the release of macOS 10.15 Catalina, but with the announcement of macOS Catalina, Apple also announced that in a “future version of macOS” there will be no pre-installed version of python. Currently, macOS does not include `python3` and has never had it pre-installed by Apple.

You can get python3 with [Anaconda](https://www.anaconda.com/) or [Homebrew](https://brew.sh/).

#### Homebrew

[[images/homebrew_website_example.png]]

For example, this is how you install `python3` with Homebrew.

```bash
brew install python3
```
#### Install Globally
To install `python-jamf` globally:

```bash
sudo pip3 install python-jamf
```

#### Install for Current User

To install it locally for the current user:

```bash
pip3 install python-jamf --user
```

If you have `/usr/local/bin/plistlib.py` make sure it is the `python3` version.

If you don't want to install `python-jamf` globally you will also need to install requests first.

```bash
pip3 install requests
pip3 install python-jamf
```

## Create an API User

To use `python-jamf` you'll need to create a service account that will interact with the Jamf Pro API. It is recommended to create a user name that describes its purpose, something like `python-jamf` or `jctl`, which you can do in the Jamf Pro administrative web interface located at:

**Settings > System Settings > Jamf Pro User Accounts and Groups**

[[images/jamf_pro-user_accounts_and_groups_example.png]]

<a name="TestYourInstall"></a>
## Test Your Install

To test your install, start a Python interpreter called REPL. **REPL** stands for **R**ead, **E**valuate, **P**rint, **L**oop. The REPL is how you interact with the Python Interpreter. Unlike running a file containing Python code, in the REPL you can type commands and instantly see the output printed out.

To start the Python interpreter, enter the following command:

```bash
python3
```

Next, create an api with the following command:

```python
import jamf
api = jamf.API()
```

Enter your credentials, note this is only interactive if you don't have a configuration file, see the example below:

	Hostname (don't forget https:// and :8443): https://example.com:8443
	username: [API USER ACCOUNT]
	Password: [API USER PASSWORD]

Then pull some data from the server and print it out.

```python
from pprint import pprint
pprint(api.get('accounts'))
```

You should see some output like this.

	{'accounts': {'groups': None,
				'users': {'user': [{'id': '2', 'name': 'james'},
									{'id': '1', 'name': 'root'}]}}}

Are you exited? Try getting these as well.

```python
pprint(api.get('computers'))
pprint(api.get('computergroups'))
pprint(api.get('policies'))
pprint(api.get('categories'))
```

You can view all of the things you can query by going to this url on your jamf server.

https://my.jamf.server:8443/api/

<a name="KeychainLoginItem"></a>
## Keychain Login Item

The Keychain login item contains configuration details for your Jamf Pro server like URL, API user account name, and password. It can be set up in several ways.

[[images/keychain_login_item_parts.png]]

### jctl

First, you can download [jctl](https://github.com/univ-of-utah-marriott-library-apple/jctl) and run the `setconfig.py` script. Please see that project for instructions.

### python-jss

Or you can use the [JSSImporter/python-jss configuration](https://github.com/jssimporter/python-jss/wiki/Configuration).

Or you can specify it in code. You either have to specify hostname, username, and password, or you have to pass in promt=True to get it to prompt if you don't specify one of the required parameters (i.e. hostname, username, password).

```bash
python3
```

This specifies all of the credentials

```python
import jamf
api = jamf.API(hostname='https://my.jamf.server:8443', username='account_name', password='secret')
```

Or to prompt for the password, use this.

```python
import jamf
api = jamf.API(hostname='https://my.jamf.server:8443', username='account_name', prompt=True)
```

<a name="DevelopmentServer"></a>
## Development Server

We "highly" recommend that you set up a Jamf Pro development server testing `python-jamf` module or anything experimental or major changes on a development server before implementing it on your production server. In case something unexpected happens it only happens development server and **NOT** your production server.

For example, if you are a Jamf Cloud customer you can get a "sandbox" server that you can experiment and test things before moving to production. Or for on-premise instances, you get a "sandbox" license that you can set up in your server infrastructure.

### Docker

Using Docker Desktop on a Mac system, you can set up a Jamf Pro "sandbox" using `docker-compose`, and that you can quickly set up and teardown without additional server infrastructure.

<p align="center">
<img src="https://github.com/univ-of-utah-marriott-library-apple/python-jamf/wiki/images/docker_mac_install.png" alt="Docker for Mac Jamf Pro Sandbox Server">
</p>

See the following GitHub repository [here](https://github.com/magnusviri/dockerfiles/tree/main/jamfpro) for instructions on this process.

Or here is an in-depth presentation, [Docker for Beginners](https://stream.lib.utah.edu/index.php?c=details&id=13418) by James Reynolds at the University of Utah, MacAdmins meeting.



