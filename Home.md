## Contents
- [How to find GUObjectArray offset manually](#how-to-find-guobjectarray-offset-manually)
- [How to find GName offset manually](#how-to-find-gname-offset-manually)
- [How to find Unreal Engine version](#how-to-find-unreal-engine-version)

## How to find GUObjectArray offset manually

In IDA, search for the string "DisableDisregardForGC" or "CloseDisregardForGC".
![image](https://github.com/user-attachments/assets/a4c994f4-94df-49af-becd-e9c207f6eaf4)

Navigate to the address that references this string.
![image](https://github.com/user-attachments/assets/3d1a78c7-adbe-4ee6-a53e-4510961b8797)

In the Pseudocode of the function, you can find the GUObjectArray offset. In the image below, the GUObjectArray offset is 0x89cd0e0.
![image](https://github.com/user-attachments/assets/42530110-3974-46c5-b636-b00dce887e28)

You can also find the GUObjectArray offset by searching the following pattern in memory:

- **Android**<br>
"DisableDisregardForGC" or "CloseDisregardForGC" pattern:<br>
`?1 ?? ff ?0 ?? ?? ?? ?1 ?? ?? ?3 ?1 ?? ?? ?? 9? ?0 ?? ?? ?0 00 ?? ?? f9`<br>
or<br>
`?1 ?? f? ?0 ?? ?? ?? ?1 21 ?? ?? 91 ?? ?? ?? 9? ?0 ?? ?? ?0 00 ?? ?? f9`
![image](https://github.com/user-attachments/assets/e763593e-7071-4c73-8d61-b8848bc66b8d)

- **iOS**<br>
`FUObjectArray::AllocateObjectPool(&GUObjectArray, int, int, bool);` pattern:<br>
`e1 ?? 40 b9 e2 ?? 40 b9 e3 ?? 40 39`
![image](https://github.com/user-attachments/assets/8a1f62ae-2eb6-4c74-92bc-bf8de2e30791)


## How to find GName offset manually
### Method 1: Hooking the `operator==(FNameEntryId, EName)` function
Find the `operator==(FNameEntryId, EName)` function in memory. The function pattern is as follows:<br>
`?8 ?? ?? ?? 08 01 ?? 91 ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? ?? 08 69 69 b8 1f 01 00 6b e0 17 9f 1a c0 03 5f d6`
![image](https://github.com/user-attachments/assets/4d1bf684-ba79-4729-bb73-85a02b4088fe)

This function is continuously called during the execution of an Unreal Engine game, and the GName is passed to the x8 register. You can use the following hooking script to obtain the GName address:
```javascript
// Intercept operator==(FNameEntryId, EName) func
Interceptor.attach(<operator==(FNameEntryId, EName) address>.add(0x8), {
    onEnter: function(args) {
        if (this.context.x8 != ptr(0x0) && JSON.stringify(this.context.x8).length > 10) {
            GName = ptr(this.context.x8);
            console.log(`[*] Got GName: ${GName}`);
            Interceptor.detachAll();
        }
    }
})
```

### Method 2: Finding the `FNamePool::FNamePool()` function
Find the `FNamePool::FNamePool()` function in memory. The function pattern is as follows:<br>
`c8 00 00 37 ?? ?? ?? ?? 00 00 ?? 91`
![image](https://github.com/user-attachments/assets/0082d709-2653-4459-8995-bb2f9f0ed9c3)

In the Pseudocode, you can check the GName offset. In the image below, the GName offset is 0xb07e0c0.
<img width="623" alt="image" src="https://github.com/user-attachments/assets/b11c5594-62d2-4fdf-9252-3569384c67f2">


## How to find Unreal Engine version

Scan the memory for the Unreal Engine version using the following patterns:<br>
UE4: `04 00 ?? 00 0? 00 00 00`<br>
UE5: `05 00 ?? 00 ?? 00 00 00`

You will find many matching addresses. There is a specific relationship between the Unreal Engine version and the discovered addresses:<br>
The address stored at `Unreal Engine version found address + 0x40` should equal the `Unreal Engine version found address`.
![image](https://github.com/user-attachments/assets/fd134eeb-2712-4798-8503-392651a73a45)

