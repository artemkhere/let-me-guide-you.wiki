Hey Peter, here is the schema for slides:
```
movie: {
    slideSchema: {
        name: 'Breathing 30sec',
        queue: [
            {
                slide: 'breathing',
                onEnd: 'next'
            },
            {
                slide: 'breathing',
                onEnd: 'next'
            },
            {
                slide: 'breathing',
                onEnd: 'stop'
            }
        ]
    }

    slideSchema: {
        name: 'Get Water',
        queue: [
            {
                slide: 'get_water',
                onEnd: 'stop'
            }
        ]
    }
}
```