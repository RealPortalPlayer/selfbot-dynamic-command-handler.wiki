Make a file under the category you like and add the suffix `.command.ts` to it.
Then add the following code to it.

```ts
// Custom dependencies imports.
import {Client, Message} from "discord.js"

// Custom constants imports.
import {ICommandResults} from "../../internal/api/constants/commands/ICommandResults"

// Custom imports.
import {Command} from "../../internal/api/commands/Command"

export class NewCommand extends Command {
    constructor(name: string, category: string) {
        super(name, category)
    }

    Execute(bot: Client, msg: Message, args: string[]): Promise<ICommandResults> {
        return new Promise<ICommandResults>(resolve => {
            // Insert code action.
        })
    }
}
```
Once a command is done, or a path of the command (when it goes into a if statement) is done, then insert this line of code:
```ts
resolve({
    result: "",
    message: ""
}
```
If it's a success, put "Success" in result but if it isn't, then put "Failed" then place your message.