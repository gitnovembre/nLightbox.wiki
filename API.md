### init(customTypes = `[]`) 
> Initilize lightbox creation, events, and fragment detection

| Parameter | Type | Info |
| :--- | :--- | :--- |
| customTypes | `Array` | Register custom lightbox types |  

```javascript
lightbox.init();
```

### feed(data)

| Parameter | Type | Info |
| :--- | :--- | :--- |
| data | `string`, `Array` | Raw data directly added to the lightbox without parsing the DOM |  

```javascript
const json = `[
    { 
        "target": "#test1", 
        "group": "lightbox-1", 
        "type": "youtube", 
        "src": "https://www.youtube.com/watch?v=QwUq8xM_8bY", 
        "autoplay": true, 
        "start": 120, 
        "rel": false, 
        "showinfo": false, 
        "controls": true, 
        "allowFullscreen": false 
    },
    { 
        "target": "#test2", 
        "group": "lightbox-1", 
        "type": "youtube", 
        "src": "https://www.youtube.com/watch?v=9rIy0xY99a0", 
        "autoplay": false, 
        "rel": false, 
        "showinfo": false,
        "controls": true, 
        "allowFullscreen": false 
    },
]`;

lightbox.feed(json);
```


### on(eventName, callback)
> Register a global lightbox event listener

| Parameter | Type | Info |
| :--- | :--- | :--- |
| eventName | `string` | Available events are `close`, `open`, `change.before`, and `change.after` |
| callback | `function` | Function to be called when the event is fired | 

```javascript
lightbox.on('open', () => {
    console.info('OPEN');
});
```


### keyExists(key) => `boolean`
> Returns true if the given element key exists

| Parameter | Type | Info |
| :--- | :--- | :--- |
| key | `string` | Element UID |

```javascript
if (lightbox.keyExists('test')) { 
    console.info('KEY EXISTS');
}
```


### open() => `Promise`
> Opens the lightbox and returns a `Promise`

```javascript
lightbox.open().then(() => {
    console.info('OPENED');
})
```


### close() => `Promise`
> Closes the lightbox and returns a `Promise`


### toggle() => `Promise`
> Toggles open/close actions and returns a `Promise` 


### next()
> Loads (if not loaded yet) and displays the next element

```javascript
lightbox.next();
```

### prev()
> Loads (if not loaded yet) and displays the previous element


### jumpToIndex(i)
> Loads (if not loaded yet) and displays the element at the given index (0 to n-1)
> Lightbox has to be already opened.

| Parameter | Type | Info |
| :--- | :--- | :--- |
| i | `number` | Element index |

```javascript
lightbox.jumpToIndex(0);
```

### jumpToKey(key)
> Loads (if not loaded yet) and displays the element with the given key
> Lightbox has to be already opened.

| Parameter | Type | Info |
| :--- | :--- | :--- |
| key | `string` | Element UID |


### isOpen() => `boolean`
> Returns true if the lightbox is open

```javascript
if (lightbox.isOpen()) {
    console.info('OPEN');
}
```

### disableUI()
> Turns the UI off

```javascript
lightbox.disableUI();
```

### enableUI()
> Turns the UI on


### toggleUI()
> Toggles the UI on/off


### count() => `number`
> Returns the current number of elements

```javascript
lightbox.count(); // 2
```