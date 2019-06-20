Hey Peter, here is the schema for slides:
```
{ // A Session
    { // Guides
        guide: 'Breathing',
        instructions: [
            { // Descriptor
                type: '<name>'
                steps: [4, 2, 4, 0]
            },
            {
                type: '<name>'
                steps: [4, 2, 4, 0]
            },
            {
                type: '<name>'
                steps: [4, 2, 4, 0]
            },
        ]
    },

    { // Guides
        guide: 'PowerPose',
        instructions: [
            { // Descriptor
                type: 'SuperHuman',
                duration: 15
            },
            {
                type: 'Star',
                duration: 20
            }
        ]
    }
}
```