**Javascript:**

    let arr = Array(3).fill(Array(3).fill(0))
    arr[1][2] = 1
    
    /*
    [0, 0, 1]
    [0, 0, 1]
    [0, 0, 1]
    */

fill() refers to the same array every time. Use map() to fix:

    let arr = new Array(3).fill(undefined).map(() => Array(3).fill(0))