## Development Server

We "highly" recommend that you set up a Jamf Pro development server testing `python-jamf` module or anything experimental or major changes on a development server before implementing it on your production server. In case something unexpected happens it only happens development server and **NOT** your production server.

For example, if you are a Jamf Cloud customer you can get a "sandbox" server that you can experiment and test things before moving to production. Or for on-premise instances, you get a "sandbox" license that you can set up in your server infrastructure.

### Docker

Using Docker Desktop on a Mac system, you can set up a Jamf Pro "sandbox" using `docker-compose`, and you can quickly set up and teardown without additional server infrastructure.

<p align="center">
<img src="https://github.com/univ-of-utah-marriott-library-apple/python-jamf/wiki/images/docker_mac_install.png" alt="Docker for Mac Jamf Pro Sandbox Server">
</p>

See the following GitHub repository [here](https://github.com/magnusviri/dockerfiles/tree/main/jamfpro) for instructions on this process.

Or here is an in-depth presentation, [Docker for Beginners](https://stream.lib.utah.edu/index.php?c=details&id=13418) by James Reynolds at the University of Utah, MacAdmins meeting.

## Virtual Environments

If you want to test & experiment with `python-jamf` before promoting it to be installed into your system site directories, a virtual environment provides one option.

The venv module provides support for creating lightweight “virtual environments” with their own site directories, optionally isolated from system site directories. Each virtual environment has its own Python binary (which matches the version of the binary that was used to create this environment) and can have its own independent set of installed Python packages in its site directories.

#### Navigate to Virtual Environments Directory

If you store your virtual environments in a specific location, navigate to that directory:

 ```bash
cd /path/to/virtual_environments

```
If not, you might consider creating a directory to manage & store virtual environments:

 ```bash
mkdir /path/to/virtual_environments

```
Then change to the directory noted above.

#### Create `python-jamf` Virtual Environment

To create a virtual environment for `python-jamf` enter the following command:

```bash
% python3 -m venv python-jamf-env

```

This will create a virtual environment for you with the following files in the virtual environment directory `python-jamf-env`:

 - bin
 - include
 - lib
 - pyvenv.cfg

####  Activate `python-jamf` Virtual Environment

To activate the virtual environment, enter the following command:

```bash
% source python-jamf-env/bin/activate
(python-jamf-env)

```

To verify your virtual environment is activated, you can enter the following command:

```bash
% which python
/path/to/virtual_environments/python-jamf-env/bin/python

```

And you should get output that the python is within the `python-jamf-env` virtual environment directory.

And if you enter the following command you can get a list of packages installed in the virtual environment.

```bash
% pip list
Package    Version
---------- -------
pip        22.0.3
setuptools 49.2.1

```

#### Install `python-jamf`
Next, to install `python-jamf` in your virtual environment, enter the following command:

```bash
% pip3 install python-jamf

```

For example...

```bash
% pip3 install python-jamf
Collecting python-jamf
  Using cached python_jamf-0.7.3-py3-none-any.whl (118 kB)
Collecting requests>=2.24.0
  Using cached requests-2.27.1-py2.py3-none-any.whl (63 kB)
Collecting keyring>=23.0.0
  Using cached keyring-23.5.0-py3-none-any.whl (33 kB)
Collecting importlib-metadata>=3.6
  Using cached importlib_metadata-4.11.1-py3-none-any.whl (17 kB)
Collecting urllib3<1.27,>=1.21.1
  Using cached urllib3-1.26.8-py2.py3-none-any.whl (138 kB)
Collecting idna<4,>=2.5
  Using cached idna-3.3-py3-none-any.whl (61 kB)
Collecting charset-normalizer~=2.0.0
  Using cached charset_normalizer-2.0.12-py3-none-any.whl (39 kB)
Collecting certifi>=2017.4.17
  Using cached certifi-2021.10.8-py2.py3-none-any.whl (149 kB)
Collecting zipp>=0.5
  Using cached zipp-3.7.0-py3-none-any.whl (5.3 kB)
Installing collected packages: certifi, zipp, urllib3, idna, charset-normalizer, requests, importlib-metadata, keyring, python-jamf
Successfully installed certifi-2021.10.8 charset-normalizer-2.0.12 idna-3.3 importlib-metadata-4.11.1 keyring-23.5.0 python-jamf-0.7.3 requests-2.27.1 urllib3-1.26.8 zipp-3.7.0

```

To verify its installed properly, enter the following command:

```bash
% ppip list
Package            Version
------------------ ---------
certifi            2021.10.8
charset-normalizer 2.0.12
idna               3.3
importlib-metadata 4.11.1
keyring            23.5.0
pip                22.0.3
python-jamf        0.7.3
requests           2.27.1
setuptools         49.2.1
urllib3            1.26.8
zipp               3.7.0

```


#### Configure Jamf Pro Credentials
Next, to configure your Jamf Pro server credentials, enter the following command:

```bash
% conf-python-jamf

Hostname (don't forget https:// and :8443): https://jamf.example.edu:8443
Username: [MyAPIUser]
Password: [hidden]
2021-11-19 21:11:15,100:     INFO: jamf.config.Config - save(): saving: /Users/[UserAccountName]/Library/Preferences/edu.utah.mlib.jamfutil.plist

```


#### Test the Connection
Next, to test the setup of `python-jamf` and your Jamf Pro server credentals & settings, enter the following command:

```bash
% conf-python-jamf -t
{'accounts': {'groups': None, 'users': {'user': {'id': '1', 'name': 'richard'}}}}

```

For more details on usage, please see [Testing Installation with Python](https://github.com/univ-of-utah-marriott-library-apple/python-jamf/wiki/Installing#testing-installation-with-python)

#### Exit Virtual Environment
After you are done testing the `python-jamf` virtual environment, you can exit with the following command:

```bash
% deactivate

```

If you want to start the `python-jamf` virtual environment in the future, change directory to the location you store your virtual environments and then enter the command:

```bash
% source python-jamf-env/bin/activate
(python-jamf-env)

```



## Running Tests

The following doesn't work as of 2020/12.

```bash
cd python-jamf

# runs all tests
python3 -m unittest discover -v

# run tests individually
python3 -m python-jamf.tests.test_api
python3 -m jamf.tests.test_config
python3 -m jamf.tests.test_convert
python3 -m jamf.tests.test_package
```

If you see an error that says something like SyntaxError: invalid syntax, check to see if you're using python3.

## Troubleshooting

### Errors
Receiving errors using different aspects of `python-jamf`?

Here are some common errors and how to fix them:

#### Which `python-jamf` is Python using?

With Python having different locations where site-packages can be stored, it can be difficult to make sure that it is using the correct version. `python-jamf` is located in one of the site-package directories. To find the location we have to look at how Python uses site-packages. Python has a hierarchical list of directories it checks for the library.

The list can be found by using Python's site command.
 ```bash
python3 -m site

```
##### List Site-Package Directories
This produces the list of site-package directories Python checks.
 ```bash
% python3 -m site
sys.path = [
    '/Users/[UserAccountName]/Documents/GitHub/jctl',
    '/Library/Frameworks/Python.framework/Versions/3.8/lib/python38.zip',
    '/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8',
    '/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/lib-dynload',
    '/Users/[UserAccountName]/Library/Python/3.8/lib/python/site-packages',
    '/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages',
]
USER_BASE: '/Users/[UserAccountName]/Library/Python/3.8' (exists)
USER_SITE: '/Users/[UserAccountName]/Library/Python/3.8/lib/python/site-packages' (exists)
ENABLE_USER_SITE: True

```
The top directory in the list is the first place that Python tries to find the particular site-package. Perform a list on the directory and see if you find `jamf` or `python-jamf` there. "jamf" was the old name that was installed pre-0.4.0. Continue down the list until you have reached where pip has installed `python-jamf` for you.

To figure out where `pip` has installed `python-jamf` for you, use this command:
 ```bash
pip show python-jamf

```
In location it will display where PIP has installed `python-jamf``.
 ```bash
% pip show python-jamf
Name: python-jamf
Version: 0.6.9
Summary: Python wrapper for Jamf Pro API
Home-page: https://github.com/univ-of-utah-marriott-library-apple/python-jamf
Author: The University of Utah
Author-email: mlib-its-mac@lists.utah.edu
License: UNKNOWN
Location: /Users/[UserAccountName]/.local/lib/python3.8/site-packages
Requires: keyring, requests
Required-by: jctl

```
By the time that you have reached the `pip` installed directory, the other `python-jamf` should have been discovered.

## Roadmap

Please see the [Roadmap in the jctl wiki](https://github.com/univ-of-utah-marriott-library-apple/jctl/wiki/Contribute#roadmap).

## Contributing

Please see the [Contribute page in the jctl wiki](https://github.com/univ-of-utah-marriott-library-apple/jctl/wiki/Contribute#how-to-contribute).

## Contributors

- Sam Forester
- James Reynolds
- Topher Nadauld
- Richard Glaser
- Tony Williams
- O'Ryan Hampton
