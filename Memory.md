Memory API

```setValue(key, value)``` - set _value_ by defined _key_

```getValue(key)``` - set value assigned to defined _key_

```setConstantMap(map)``` - set defined constant _map_

Constant API

```defineConstant(key, value)``` - - set _value_ by defined constant _key_ 

Example:
```
class DevelopmentConstantMap extends ConstantMap {

    constructor() {
        super();
        
        this.defineConstant("YOUR_CONSANT", "YOUR_VALUE");
    }

}
```