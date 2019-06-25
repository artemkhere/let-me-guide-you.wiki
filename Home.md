Hey Peter, here is the schema for slides:
```
[ // A Session
    { // Guides
        guideName: 'Breathing',
        instructions: [
            { // Descriptor
                type: 'Normal'
                stepDuration: [4, 2, 4, 0]
            },
            {
                type: 'Normal'
                stepDuration: [4, 2, 4, 0]
            },
            {
                type: 'Normal'
                stepDuration: [4, 2, 4, 0]
            },
        ]
    },

    { // Guides
        guideName: 'PowerPose',
        instructions: [
            { // Descriptor
                type: 'SuperHuman',
                stepDuration: 15
            },
            {
                type: 'Star',
                stepDuration: 20
            }
        ]
    }
]
```