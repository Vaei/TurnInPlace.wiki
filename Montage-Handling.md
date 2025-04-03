# <img align="right" width=128, height=128 src="https://github.com/Vaei/TurnInPlace/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Customizing what the Turn In Place system does when playing montages is required for achieving your desired behaviour

By default, any montage that has root motion enabled will pause the turn in place system. This means it will act as if there is no turn in place system.

You can find relevant settings for controlling this behaviour in your AnimSet Params:

![image](https://github.com/user-attachments/assets/56115a14-e0b9-4f5d-bd3e-431a5ce15972)

> [!CAUTION]
> Montages that have root motion disabled will continue to turn in place
> <br>You generally should not enable root motion for an idle montage simply to achieve this behaviour

There are two metadata curves you can add to specific animations or montages to modify their behaviour. By default they are named `PauseTurnInPlace` and `LockTurnInPlace`.

![image](https://github.com/user-attachments/assets/9d0eaadf-e862-4706-a144-0e9a0b626199)

You can also specify specific montages in your Params to modify their behaviour:

![image](https://github.com/user-attachments/assets/90b54281-13fc-4038-9ae3-fbf829c292f2)
