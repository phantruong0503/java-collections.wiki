# HashMap
## Tính chất
* Bất đồng bộ
* Không giữ được thứ tự khi add thêm phần tử mới vào
* Key = null -> table[0]
* Key -> hash(Key) -> table[i] mà bị trùng, nếu cùng Key thì update value của Key đó

## Workflow
![wk](https://gpcoder.com/wp-content/uploads/2017/11/hash-map-put-flow.png)

![workflow](https://gpcoder.com/wp-content/uploads/2017/11/HashMapInternalStructure.png)
