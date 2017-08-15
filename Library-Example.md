# Setup
```javascript
const blockforgeOptions = {
  // Set the web socket URL
  server: `http://localhost:8080`, // optional

  // Set block detection options
  blocks: {
    'blue-square-block': {
      shape: {
        x: 100,
        y: 100,
        tolerance: {
          x: 0.5,
          y: 0.5,
        }
      },
      color     : {
        value: {
          red  : 0,
          green: 0,
          blue : 255
        },
        tolerance: {
          red  : 0.5,
          green: 0.5,
          blue : 0.5
        }
      }
    }
  }
};

// Create an instance
const blockforge = new Blockforge(blockforgeOptions);
```

# Channel
```javascript
const channelOptions = {
  name: `My Blockforge Channel`
};

const channel = new blockforge.Channel(channelOptions);

channel.listenFor(`blue-square-block`)
  .then(({block, context}) => {
    const position = block.position;
    const color    = block.color;

    const sender    = context.sender // 'server' or 'local'
    const detected  = context.detected;
    const removed   = context.removed;
    const neighbors = context.neighbors;
  });

```