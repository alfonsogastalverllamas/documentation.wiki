## Working with the OVA

### 1. Execute the Virtual Machine on Oracle VM VirtualBox (NPGW-DOCKER)

It is a Ubuntu (64 bit) VM. When you initiate it will deliver to a user login where you have to pass the user and the password:

**User**: npgw

**Password**: npgw

Once you have entered you are logged into the Graphical User Interface of Ubuntu:

<<01 Ubuntu.png>>

### 2. How to compile the solution

1. Open the Ubuntu terminal (as npgw@npgw-1-2. This is by default) and perform the following commands:

```bash
cd Project/ott/
ll
```

2. Understanding the ott structure
<<02 Ott structure.png>>

* **ott-cloud**
* **ott-common**
* **ott-integration-services**
* **ott-it**
* **ott-parent**
* **src**
* **pom.xml**

3. Build the solution

```bash
mvn clean install -pl '!ott-it'
```
**Note:** With *-pl '!ott-it'* we skip the tests.

Result should be:
```
SHOW BUILD SUCCESS HERE
```

### 3. How to perform