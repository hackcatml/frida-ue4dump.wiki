## Contents
- [How to find GUObjectArray offset manually](#how-to-find-guobjectarray-offset-manually)
- [How to find GName offset manually](#how-to-find-gname-offset-manually)

## How to find GUObjectArray offset manually

In IDA, search for the string "DisableDisregardForGC" or "CloseDisregardForGC".
![image](https://github.com/user-attachments/assets/a4c994f4-94df-49af-becd-e9c207f6eaf4)

Navigate to the address that references this string.
![image](https://github.com/user-attachments/assets/3d1a78c7-adbe-4ee6-a53e-4510961b8797)

In the Pseudocode of the function, you can find the GUObjectArray offset. In the image below, the GUObjectArray offset is 0x89cd0e0.
![image](https://github.com/user-attachments/assets/42530110-3974-46c5-b636-b00dce887e28)

You can also find the GUObjectArray offset by searching the following pattern in memory:

- **Android**<br>
"DisableDisregardForGC" or "CloseDisregardForGC" pattern<br>
`?1 ?? ff ?0 ?? ?? ?? ?1 ?? ?? ?3 ?1 ?? ?? ?? 9? ?0 ?? ?? ?0 00 ?? ?? f9`<br>
or<br>
`?1 ?? f? ?0 ?? ?? ?? ?1 21 ?? ?? 91 ?? ?? ?? 9? ?0 ?? ?? ?0 00 ?? ?? f9`
![image](https://github.com/user-attachments/assets/e763593e-7071-4c73-8d61-b8848bc66b8d)

- **iOS**<br>
FUObjectArray::AllocateObjectPool(&GUObjectArray, int, int, bool); pattern<br>
`e1 ?? 40 b9 e2 ?? 40 b9 e3 ?? 40 39`
![image](https://github.com/user-attachments/assets/8a1f62ae-2eb6-4c74-92bc-bf8de2e30791)

## How to find GName offset manually
WIP