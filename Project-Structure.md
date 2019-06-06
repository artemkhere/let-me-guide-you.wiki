# Directory Structures

The directory structure for our project will follow a feature-based folder naming system. Instead of splitting React Views, Reducers, Actions, Stylesheets, etc. into their own categories, instead we will house assets that are used for a particular feature inside of that specific feature folder.

An example of what that looks like for this project:
```
├── app
│   ├── player
│   └── slides
│       ├── breathing
│       ├── drinking-water
│       └── talking-to-self
├── node_modules
└── tests
```