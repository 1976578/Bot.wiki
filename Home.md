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

> Line 44 - 46
The instruction _**to test whether the code variable is wrong**_, the specific usage method is as follows:`[cmd <num>`

> Line 50 -51
The execution of Bot must be instructed, in which _**"TOKEN"**_ is stored in `setting.json`

## 2.Main.py
![image](https://user-images.githubusercontent.com/89332166/166244339-9fe7b4f1-9e89-4265-a9f5-3b49337cae95.png)
Can be regarded as a _**category**_

![image](https://user-images.githubusercontent.com/89332166/166256751-23e10f83-5331-4e57-8bfd-47781533fc95.png)
_**define and guide**_

![image](https://user-images.githubusercontent.com/89332166/166257233-e5453391-6bdb-4df2-a2dc-fa7b8cc41681.png)
Latency _**test for bot message sending**_. The specific usage is as follows:`[ping`