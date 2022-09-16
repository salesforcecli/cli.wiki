We recommend that you use Visual Studio Code's (VS Code) built-in debugger to debug your plugin because the plugin generated from `sf dev generate plugin` already includes debugging configuration settings for VS Code. 

VS Code has two core debugging modes: `launch` and `attach`.  See [Launch versus attach configurations](https://code.visualstudio.com/Docs/editor/debugging#_launch-versus-attach-configurations) for more info. We show how to use use both modes in this section.

# Debug a Command

Debugging a command involves passing different arguments or flags during a debug session. For this use case, we recommend you use the `attach` debug mode in VS Code for a better experience.

For the `attach` mode, the Node.js process must be listening for a debugging client. Because oclif plugins use `bin/dev` as the main executable, set the `NODE_OPTIONS` environment variable to pass options to it like this:

For bash or zsh:
```shell
export NODE_OPTIONS='--inspect-brk'
```

For PowerShell: 
```powershell
$Env:NODE_OPTIONS = '--inspect-brk'
```

Now let's debug the `hello world` command that's included in the plugin generated with `sf dev generate plugin` and see how the hello message is created. 

**NOTE**: We provide line numbers to help you find specific parts of the code. But the line numbers are for a _freshly-generated_ file from `sf dev generate plugin`. If you've updated the `hello world` files since generating the plugin, then the line numbers will be different. 

1. In VS Code, open the top-level directory of your plugin.

2. Open `src/commands/hello/world.ts` and set a breakpoint on the line with code `const time = new Date().toDateString();` (line 40, in the `run()` method) by clicking on the editor margin or using F9 on the line:

    <img width="500" alt="VS Code with breakpoint" src="https://user-images.githubusercontent.com/63259011/190721772-2d4ce039-fda1-40ed-a6c0-8bb11ce8a367.png">

3. In a terminal, run the `hello world` command using `bin/dev`, the process now waits for a debugger to continue the execution; be sure you've set the NODE_OPTIONS env variable as described above:

    ```
    ./bin/dev hello world
    Debugger listening on ws://127.0.0.1:9229/22bc83d3-0b97-4dbb-b228-1697d0a0878a
    For help, see: https://nodejs.org/en/docs/inspector
    ```

4. Now attach the VS Code debugger to the CLI process from the previous step, to do that select the `Run and Debug` icon in the Activity Bar on the side of VS Code:

<img width="484" alt="vscode-debug-step-4" src="https://user-images.githubusercontent.com/6853656/189948952-02ce0068-94b3-4732-8b49-3350f92baba7.png">


then select the configuration named `Attach` using the Configuration dropdown in the `Run and Debug` view and press <kbd>F5</kbd> to start a debug session.

Once the debugger is attached it will jump to line 3 of `bin/dev` as that's where the process start, you can continue the execution by pressing `Continue` in the `Debug toolbar` or <kbd>F5</kbd>

5. After continuing with the execution you should see the debugger stop at the breakpoint set in step 2, if you look at the `VARIABLES` section you can see value of the local variables like `flags` and `time`: 

<img width="1048" alt="vscode-debug-step-5" src="https://user-images.githubusercontent.com/6853656/189949033-adb49b91-4b0c-4813-8fea-81698387b706.png">

At this point the `message` variable is still undefined, that's because the debugger stopped right at line 40 which is where the variable is defined and initialized.

You can also set breakpoints after the debug session started. Try setting one at line 41 and press <kbd>F5</kbd>, the debugger will now stop at the next breakpoint.
If you hover over `message` on line 41 while the debugger is waiting you can see it holds the message to print:

<img width="1048" alt="vscode-debug-step-5 1" src="https://user-images.githubusercontent.com/6853656/189949090-78dfb693-8323-4bbc-9550-92a0705e4751.png">

If you want to dig into a function or method call, you can click on the `Step Into` option in the `Debug Toolbar` while on the line and the debugger jump to its definition.

To continue debugging over the next lines press `Step Over` in the `Debug Toolbar` or <kbd>F10</kbd>, after you are done press `Continue` or <kbd>F5</kbd> to continue with the execution or `Disconnect` to deattach VS Code from the process.

6. After you finished a debug session make sure to unset the `NODE_OPTIONS` environment variable:

bash/zsh:
```shell
unset NODE_OPTIONS
```

PowerShell
```powershell
$Env:NODE_OPTIONS = ''
```

# Debug a Test

Unlike debugging a command, you don't need to pass any options to a test as those are already in code.
For this case we will use the `launch` debug mode in VS Code to debug the `hello world` command unit test.

1. Open `test/commands/hello/world.test.ts` and set a breakpoint on line 24:

<img width="1011" alt="vscode-debug-test-step-1" src="https://user-images.githubusercontent.com/6853656/189949274-05d01e57-c770-4439-84b2-6a5aba782692.png">

2. Select the configuration named `Run Current Test` using the Configuration dropdown in the `Run and Debug` view and press <kbd>F5</kbd> to start a debug session.

<img width="706" alt="vscode-debug-test-step-2" src="https://user-images.githubusercontent.com/6853656/189949351-f18d8e68-7e7b-4da4-9812-925fecf01ced.png">

3. In this mode VS Code starts the Node.js process to run the current open test file, then the execution stopped right at the first breakpoint.
Try hovering over the `result` object on line 24 to see the JSON output the command in the test case returned:

<img width="1015" alt="vscode-debug-test-step-3" src="https://user-images.githubusercontent.com/6853656/189949493-5dbd2cb4-1e70-4b00-90fa-4c75f4afaca1.png">

To continue debugging over the next lines press `Step Over` in the `Debug Toolbar` or <kbd>F10</kbd>, after you are done press `Continue` or <kbd>F5</kbd> to continue with the execution or `Stop` to finish the Node.js process.
