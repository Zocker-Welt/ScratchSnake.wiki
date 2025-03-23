```
 __ __ __     __ __ __   __ __ __    __ _     __ __ __   __ __ __   __   __
/  __ __/    /   _ __/  /  __ __/   /    \   /__   __/  /   _ __/  / /__/ /     
\__ __  \   /   /__ _  /   __  \   /  /\  \    /  /    /   /__ _  /  __  /    
/__ __ _/  /__ __ __/ /__ /  \__\ /_ /  \_ \  /__/    /__ __ __/ /_/  /_/

         __ __ __     __   __    __ _     __  __      __ __ __
        /  __ __/    /  \ /  /  /    \   |  |/ /    /   __ __/
        \__ __  \   /  / \  /  /  /\  \  |     \   /   __ __/
        /__ __ _/  /__/ \__/  /__/  \__\ |__|\__\ /__ __ __/
```

You need to have NodeJs installed. Download it here: https://nodejs.org/en/download

# Installation
1. Save the folder "ScratchSnakeNode" to your computer
2. In the folder create a .js file
3. Write you code there

# Requierments
**axios**


# User
**Import the module:**
```js
const { User } = require("./user.js");
```

**Create a user class:**
```js
let user = new User("Zocker_Welt");
```

**Update a user class:**
```js
await project.update();
```

**Attributes:**
```js
user.raw_json
user.id // User ID
user.scratchteam // Is user a scratchteam member
user.join_date
user.logo // .png link
user.wiwo // What I'm working on section
user.bio // About me section
user.country
```

**Methods:**
```js
await user.messages() // Message count
await user.featured_json() // Featured project json
await user.new_scratcher() // Is user a new scratcher
await user.ocular() // User status json
await user.follower_count()
await user.following_count()
```

# Project
**Import the module:**
```js
const { Project } = require("./project.js");
```

**Create a project lass:**
```js
let project = new Project("1001304833");
```

**Update a project class:**
```js
await project.update();
```

**Attributes:**
```js
project.raw_json
project.title
project.instructions
project.notes
project.comments // Are comments allowed
project.author
project.logo // .png link
project.created // Creation date
project.modified // Last modification date
project.shared // Share date
project.views
project.loves
project.favs
project.remixes
project.token // Project token
```