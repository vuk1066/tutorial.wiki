http://hysterical-amusement.surge.sh/  🚀 

## main lifecycle methods: 

```
componentWillMount()
componentDidMount()
componentWillReceiveProps()
shouldComponentUpdate()
componentWillUpdate()
componentDidUpdate()
componentWillUnmount() 
```

1 ```componentWillMount()``` method is called before the ```render()`` method when a component is being mounted to the DOM.1 

2   The best practice with React is to place API calls or any calls to your server in the lifecycle method ```componentDidMount()```. This method is called after a component is mounted to the DOM. Any calls to ``` setState()``` here will trigger a re-rendering of your component. When you call an API in this method, and set your state with the data that the API returns, it will automatically trigger an update once you receive the data.The componentDidMount() method is also the best place to attach any event listeners you need to add for specific functionality. 

3 ```componentWillReceiveProps()``` is called whenever a component is receiving new props. This method receives the new props as an argument, which is usually written as ```nextProps```. You can use this argument and compare with this.props and perform actions before the component updates

4 Another method is ```componentDidUpdate()```, and is called immediately after a component re-renders. When a page first loads, all components are mounted and this is where methods like ```componentWillMount()``` and ```componentDidMount()``` are called. After this, as state changes, components re-render themselves.