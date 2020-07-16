Upon a card insertion, the card is detected automatically. In case, another card reader is inserted, the application will
* switch to a new card in case the other reader is empty
* not take any action in case another card is being displayed
The active card (and reader) selection can be switched in the <b>Readers</b> menu item.

Because we are inserting a new card, we need to authenticate to it. The application will detect the card type and use the corresponding default test key (or ask for the most common test key use otherwise). If you've already changed the test key to a new value, the authentication will fail. In that case, further attempts to authenticate are blocked - unless you change the <b>cards.ini</b> file (and fill in the correct authentication key).

### Authentication
The card authentication is executed as follows:
1) If the card is present in **cards.ini** file, the authentication is performed, if **auth = true** is set and the key value is not in invalid format
2) If the card is not present in the file (e.g. new card inserted), or the key is invalid, a default test key is searched for.
    1) If the test key is found the card is authenticated **immediately** with it as **we suppose user did not change the test key**.
    2) If no test key found the user is asked whether to use the common test key 4041..4E4F.

##### Activity diagram: authentication
   
   ![Authentication activity diagram](https://github.com/crocs-muni/JCAppStore/blob/master/readme-res/auth-activity-diagram.png)

### Keys
We support only the one-valued key versions. Each card needs three different keys in order to authenticate to it as an administrator (to modify or display its contents): ENC, MAC, DEK. These three keys can be derived from the one "Master key" using a <I>diversification method</i>.

In <b>cards.ini</b> file in <u>[your documents folder]/JcAppStore/data</u> you can specify only the master key value, the diversification method (default: none) and whether the store should authenticate to the desired card (auth = true/false). This file contains every card that has been inserted since the installation - in case there are multiple cards present, search the card by ID. The ID value is displayed every time some warning pops up (or when the card is successfully authenticated to, in the middle of the main menu bar).

### Unknown test key
In case the JCAppStore fails to authenticate to your card even though you did not change the test key, let us know. We will add the card to our list as it is unknown card type.