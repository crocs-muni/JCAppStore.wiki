### Disabled Smart Card Resource Manager
A smart card daemon (service) must be running on the host computer in order to communicate with smart cards.
#### Windows
The service is a part of the operating system. In case it is not running, enable the service. Search "Services" in your programs and enable all services that contain "Smart Card" in their name. Up to Windows 8, only one service exists. From Windows 10, there are two services that must be enabled: **Smart Card service** and **Certificate Propagation service**.

> Note: plug-in the smart card before service enablement. It might turn these services on. Also, your OS will consider the services wasteful otherwise: they will be most likely shut down again.

#### UNIX-like OS: Linux, Mac and other OS
Install the PC/SC driver and make sure the driver is running. You can download any driver, a good working one is [OpenSC](https://github.com/OpenSC/OpenSC/wiki/Quick-Start-with-OpenSC). It is also available through various distributions and packaging systems for Linux.

### New Card Insertion
Upon a card insertion, the card is detected automatically. In case another card reader is inserted the application will
* switch to a new card in case the other reader is empty
* not take any action in case another card is being displayed
The active card (and reader) selection can be switched in the <b>Readers</b> menu item.

Because we are inserting a new card, we need to authenticate to it. The application will detect the card type and use the corresponding default test key (or ask for the most common test key use otherwise). If you've already changed the test key to a new value, the authentication will fail. In that case, further attempts to authenticate are blocked - unless you change the <b>cards.ini</b> file (set `auth=true` and fill in the correct authentication key).

### Authentication
The card authentication is executed as follows:
1) If the card is present in **cards.ini** file, the authentication is performed, if **auth = true** is set and the key value is not in invalid format
2) If the card is not present in the file (e.g. new card inserted), or the key is invalid, a default test key is searched for.
    1) If the test key is found the card is authenticated **immediately** with it as **we suppose user did not change the test key**.
    2) If no test key found the user is asked whether to use the common test key 4041..4E4F.

##### Activity Diagram: Authentication
   
   ![Authentication activity diagram](https://github.com/crocs-muni/JCAppStore/blob/master/readme-res/auth-activity-diagram.png)



### Keys
We support only the one-valued key input. Each card needs three different keys in order to authenticate to it as an administrator (to modify or display its contents): ENC, MAC, DEK. These three keys can be derived from the one "Master key" (the only one we support) using a <i>diversification method</i>.

Important file is <b>cards.ini</b> file in <u>[your user home folder]/JcAppStore/data</u>. This file contains every card that has been inserted since the installation - in case there are multiple cards present, search the card by ID. The ID value is displayed every time some warning pops up (or when the card is successfully authenticated to, in the middle of the main menu bar).

#### Custom master key ####

We do not recommend to change default master key if you don't have a reason to do so 
(e.g. you know you have to). However, if you've already changed it (or the application doesn't know the default test key for your card), 
then you need to modify the **cards.ini** file.

1) Locate the file in \[your user home folder\]/JCAppStore/data/
2) Search for your card block, beginning with \[card id value here\]. The card id can be obtained from the store (just plug in the card, the error message will show you the card id).
3) Modify the key field - set the correct master key value (in hex string: characters 0-9A-F, we don't support the 3-piece keys yet).
4) Modify the auth field - set value to true if not set, for the store to actually try to authenticate to the card.

### Unknown Test Key
In case the JCAppStore fails to authenticate to your card although you did not change the test key, let us know. We will add the card to our list as it is unknown card type.