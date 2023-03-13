Offline installation
=====================

# 1. download nodejs
https://nodejs.org/dist/v16.14.0/node-v16.14.0-linux-x64.tar.xz

# 2. upload zip file to server, unzip file

# 3. Set the system environment variable for Node.js
~~~bash
$ vi /etc/profile.d

#!/bin/sh
export PATH=/opt/node-v12.16.2-linux-s390x/bin:$PATH
~~~

# 4. Restart your terminal or access session to make the environment variable effective.

# 5. Verify the installation with the following commands
~~~bash
$ node -v
$ npm -v
~~~

# 6. download APM
https://github.com/sclab-io/sclab-apm/archive/refs/heads/main.zip

# 7. upload to server, unzip file

# 8. Continue next step
https://github.com/sclab-io/sclab-apm#4-create-env