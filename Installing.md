<a name="QuickStart"></a>
### Quick Start

#### Installing

For those that want to try `python-jamf` quickly here are some general steps:

 - Install Module & Requirements: `sudo pip3 install python-jamf`
 - Create an Jamf Pro API User
 - Enter hostname, username, and password
 - Test: `conf-python-jamf -t`

#### Uninstalling

Uninstalling `python-jamf` is easy if you installed it via `pip`. `pip` is the **P**ackage **I**nstaller for **P**ython.

To uninstall `python-jamf` run the following command:

```bash
sudo pip3 uninstall python-jamf
```

For more details on the steps see below...

<a name="TestedOperatingSystems"></a>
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
<a name="Installation"></a>
### Installation

In the past, Apple has always pre-installed Python 2 with macOS. And still did come with the release of macOS 10.15 Catalina, but with the announcement of macOS Catalina, Apple also announced that in a “future version of macOS” there will be no pre-installed version of python. Currently, macOS does not include `python3` and has never had it pre-installed by Apple.

You can get python3 with [Anaconda](https://www.anaconda.com/) or [Homebrew](https://brew.sh/).

<a name="Uninstall"></a>
### Uninstall

Uninstalling `python-jamf` is easy if you installed it via `pip`. pip is the package installer for Python. To uninstall `python-jamf` run the following command:

```bash
sudo pip3 uninstall python-jamf

```

`pip` will ask you if you want to remove the repositories.

```bash
% sudo pip3 uninstall python-jamf
Found existing installation: python-jamf 0.4.7
Uninstalling python-jamf-0.4.7:
  Would remove:
    /Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/jamf/*
    /Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/python_jamf-0.4.7.dist-info/*
    /Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/tests/*
Proceed (y/n)?

```

Enter "y" and `python-jamf` will be removed.

If downloaded via other means you will have to find the package and delete it from there. To find where an older `python-jamf `version is hiding, look below in the troubleshooting section.


#### Homebrew

[[images/homebrew_website_example.png]]

For example, this is how you install `python3` with Homebrew.

```bash
brew install python3
```
#### Install
To install `python-jamf`:

```bash
sudo pip3 install python-jamf
```

<a name="CreateAPIUser"></a>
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

First, you can download [jctl](https://github.com/univ-of-utah-marriott-library-apple/jctl) and run the `conf-python-jamf` script. Please see that project for instructions.


