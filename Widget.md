# Widget Node
The widget node accessible from the NodeRed flow.
### Input
The input can take in the following message:
```
{
    //If we should set the value or get the current value
    topic: "set/get",
    outputOnOthers: true, //Set outputOnOthers to false to disable output when we set the value
    payload: {
        //Widget specific payload
    }
}
```
### Output
There are two outputs. The top output is called `output` and the bottom output is called `get`. When the value changes it will be sent via the output and if the node is requesting it's value (for example when NodeRed restarts and the value is unknown) it will send a message to the `get` output requesting the value.
#### Output `output`
```
{
    //If this was set or a response to a get message
    topic: "set/get",
    payload: {
        //Widget specific payload
    }
}
```
#### Output `get`
```
{
    //If this was set or a response to a get message
    topic: "get",
    payload: {
        //Widget specific payload
    }
}
```


