**Javascript:**

    let map = new Map()
    map.set(key, value)
    
    let map2 = new Map([[3, 4]]) // map2: {3 => 4}

The key can be any type.
The key of a map is unique. For using an object as a key, unique means '==='.

    let arr = [0, 1]
    map.set(arr, 1)
    map.has(arr) // true
    map.has([0, 1]) // undefined
    map.get(arr) // 1

Even though the type and value of arr and [0, 1] are the same, they do not point to the same instance.

-----------------------------------

    [...map.values()] // [value1, value2, value3, ...]
    [...map.keys()] // [key1, key2, key3, ...]
    [...map.entries()] // [[key1, value1], [key2, value2], [key3, value3], ...]

    let mapAsc = new Map([...map.entries()].sort()) // Sort a map based on keys
    let mapDesc = new Map([...map.entries()].sort((a, b) => b[1] - a[1])) // Sort a map based on values