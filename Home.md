Up and Running on Ubuntu 16.04:

`sudo apt-get install python-pip`
`sudo pip install setuptools`
`git clone https://github.com/ibrewster/p4d.git`
`cd p4d`
`sudo python ./setup.py install`
`python`
`>>> import p4d`
`>>> db = p4d.connect(user="username", password="p@assw0rd", host="10.70.0.2")`
`>>> cursor = db.execute("SELECT * FROM Appt")`
`>>> data = cursor.fetchall()`
`>>> print(data)`