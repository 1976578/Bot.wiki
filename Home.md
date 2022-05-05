Welcome to the Bot wiki!
![logo](https://user-images.githubusercontent.com/89332166/166234448-18ec2d24-90b2-4d45-a034-fbd31f1edaa3.jpg)
This wiki will **_explain how the functions of each directive are useful_**

# 1.Bot.py
`setting.json` file is the **_main file of the bot_**
![image](https://user-images.githubusercontent.com/89332166/166234841-e1b824bf-0c3c-4cc3-9504-a1e7ac9bcddc.png)

The above code is the code that defines various functions
![image](https://user-images.githubusercontent.com/89332166/166235245-611b82af-0c27-48a1-9e0a-7e6e1dfa5876.png)

The code is connected to a json file, and the json file stores the core data of the program

![image](https://user-images.githubusercontent.com/89332166/166238470-9d2e2bf8-707c-46f8-b7e5-6b937e5f3d39.png)
> Line 14 - 16
When it is detected that the Bot is _**online**_`

> Line 18 -21
Detect when a member _**joins**_ the server, send a **_welcome_** message

> Line 23 - 26
Detect when a member _**leaves**_ the server, send a _**leave**_ message

> Line 28 - 31
This is a necessary instruction to _**cancel the loading**_ code. The specific usage method is as follows:`[unload <extension>`

> Line 33 - 36
This is a necessary instruction to _**load**_ the code. The specific usage method is as follows:`[load <extension>`

> Line 38 - 41
This is a necessary instruction to _**reload**_ the code. The specific usage is as follows:`[reload <extension>`

![image](https://user-images.githubusercontent.com/89332166/166395692-6f0064fa-14bc-44d7-a051-fb5fd83fe668.png)
> Line 50 -51
The execution of Bot must be instructed, in which _**"TOKEN"**_ is stored in `setting.json`

# 2.Main.py
![image](https://user-images.githubusercontent.com/89332166/166244339-9fe7b4f1-9e89-4265-a9f5-3b49337cae95.png)
Can be regarded as a _**category**_

![image](https://user-images.githubusercontent.com/89332166/166256751-23e10f83-5331-4e57-8bfd-47781533fc95.png)
_**define and guide**_

![image](https://user-images.githubusercontent.com/89332166/166257233-e5453391-6bdb-4df2-a2dc-fa7b8cc41681.png)
Latency _**test for bot message sending**_. The specific usage is as follows:`[ping`

![image](ht_**Giverole and its subcommands**_tps://user-images.githubusercontent.com/89332166/166394218-033466bf-689e-4116-b44a-8c3c36490499.png)
Instructions for _**testing code**_. The specific usage is as follows:`[hi`

![image](https://user-images.githubusercontent.com/89332166/166394480-73ef2af1-1e30-4de9-ab89-65986f101683.png)
Can be used to understand the current construction status of _**FYR**_. The specific usage is as follows:`[FYR`

![image](https://user-images.githubusercontent.com/89332166/166394643-66d104d4-ec0e-40e3-98d4-2308a7839a47.png)
Let the bot _**repeat what the user said**_, used to announce _**important events**_. The specific usage is as follows:`[sayd <msg>`

![image](https://user-images.githubusercontent.com/89332166/166395006-0c9e22b1-0ffa-49e7-ae84-38af36d4a896.png)
_**Eliminate test information**_, _**testers use**_ instructions. The specific usage is as follows:`[clean <num>`

![image](https://user-images.githubusercontent.com/89332166/166395598-2b936613-c9e2-48e0-8cc5-e6fa271597cf.png)
Instructions for **_testing code variables_** for errors. The specific usage is as follows:`[cmd <num>`

> _**Giverole and its subcommands**_
![image](https://user-images.githubusercontent.com/89332166/166396146-709f2848-d7a3-44e8-bfe4-d06c9fae6aee.png)
give _**membership group**_. Its subcommands are:

> `[giverole giveadmin <member>`

> `[giverole giveguest <member>`

> `[giverole giveimportadmin <member>`
# 3.React.py
There is _**only one instruction for this category**_
![image](https://user-images.githubusercontent.com/89332166/166407754-d0ec2a2d-b6ca-447e-a513-4b85b8f41837.png)
When _**entering**_ `[logo`, the FLA Studio Logo will be sent
# 4.Event.py
![image](https://user-images.githubusercontent.com/89332166/166408000-fbd88133-79d3-4ea5-a8fa-cb50eba2c977.png)
When _**entering a keyword**_, the Bot will send 'FLA Bot Here! I can help you!'

_**Keywords:**_
1. FLA Bot
2. FLA Bot!
3. Help me
4. Help me!

![image](https://user-images.githubusercontent.com/89332166/166408233-b6ecf5ce-4728-4d4f-a5cd-d0a9805351b7.png)
This code will be responsible for _**detecting errors**_

# 4.Classes.py
![image](https://user-images.githubusercontent.com/89332166/166472590-5239dc0c-45ef-4e96-833e-6d07c063956e.png)
_**Create**_ and _**manage taxonomies**_

#5.Setting.json
![image](https://user-images.githubusercontent.com/89332166/166473053-52ef8da1-1f74-4d01-ad3c-48e42f5e95e2.png)
_**Important information**_ needed to store the _**code**_


To see all commands, type `[help`

To see how to use the command, enter `[help <command name>`