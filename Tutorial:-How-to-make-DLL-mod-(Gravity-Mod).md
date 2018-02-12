Hardest part of modding is research how can you make your mod functional.
It took me easily one day to find what i want, so using notepad and finding functions you want will easily save hours and hours.

### Here is what i did to create Gravity mod.

Open Assembly-Csharp -> Assembly-Csharp.dll -> - -> FPSRigidBodyWalker. (Image is here to help you)

![](https://i.gyazo.com/ff053dd194a2c645b8dda09912b0f702.png)


It is recommended have your functions under LateUpdate, because it makes sure they don't activate too early and don't work. Of course there are expections.