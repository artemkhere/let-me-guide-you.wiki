Hey Peter, here is the schema for slides:
```
movie: {
    scene: {
        name: 'Breathing 30sec',
        actors: [
            {
                actorName: 'breathing',
                onEnd: 'next'
            },
            {
                actorName: 'breathing',
                onEnd: 'next'
            },
            {
                actorName: 'breathing',
                onEnd: 'stop'
            }
        ]
    },

    scene: {
        name: 'Get Water',
        actors: [
            {
                actorName: 'get_water',
                onEnd: 'stop'
            }
        ]
    }
}
```