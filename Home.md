Hey Peter, here is the schema for slides:
```
movie: {
    scene: {
        sceneName: 'Breathing 30sec',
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
        sceneName: 'Get Water',
        actors: [
            {
                actorName: 'get_water',
                onEnd: 'stop'
            }
        ]
    }
}
```