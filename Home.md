Schema for the Sessions, Guides and Instructions.
```json
            [ // A Session
                { // A Guide
                    guideName: 'RepeatWords',
                    instructions: [
                        { // An Instruction
                            duration: [2.5],
                            instructionsText: 'this is NOTHING to me!'
                        },
                        { // An Instruction
                            duration: [2.5],
                            instructionsText: 'this is NOTHING to me!'
                        },
                        { // An Instruction
                            duration: [2.5],
                            instructionsText: 'this is NOTHING to me!'
                        },
                    ]
                },

                { // A Guide
                    guideName: 'Breathing',
                    instructions: [
                        { // An Instruction
                            duration: [4, 2, 4, 0],
                        },
                        {
                            duration: [4, 2, 4, 0],
                        },
                        {
                            duration: [4, 2, 4, 0],
                        },
                    ]
                },

                { // Guide
                    guideName: 'PowerPose',
                    instructions: [
                        { // An Instruction
                            duration: [15],
                        },
                        {
                            duration: [20],
                        }
                    ]
                }
            ];
```