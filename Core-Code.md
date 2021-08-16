** I'm trash at documentation and naming things so Core Code is what you have to deal with

The core code is the command handler as I like to call it. This is the code that takes an input and converts it to a function call. That is how the command system works. Here is a explanation on how that very code works.

You may want to look at the code before I break down this chuck of code into bits.

# main input method
# ------------------------------------------------------------------------------------------------------------
        ## CLI type input thing..
        while running:
            # I would like to make things look nicer but that's not my thing :P
            for i in todo_list.keys():
                label = list(todo_list.get(i))[1]
                title = i
                desc = list(todo_list.get(i))[0]
                print('{label} {title}      ({desc})'.format(label=str(label).replace('_', ' '), title=str(title).replace('_', ' '), desc=str(desc).replace('_', ' ')))
            
            ## Tab auto complete
            def completer(text, state):
                global allowed_commands
                options = [i for i in allowed_commands if i.startswith(text)]
                if state < len(options):
                    return options[state]
                else:
                    return None
            
            readline.parse_and_bind("tab: complete")
            readline.set_completer(completer)
            
            try:
                usr_input = input('>> ').split(' ')
            except KeyboardInterrupt:
                quit()
            cls()
            command = usr_input.pop(0)
            # Get flags from list
            flags = ''
            for i in usr_input:
                flags += "'"+str(i) + "',"
            if command in allowed_commands:
                # Before you look down upon me for this line of code, just know I can't think or find any other "good" way to convert a string into a func call (If those are the right terms) 
                eval(str(command)+str(f'({flags})'))
            else:
                if command.startswith(disallowed_command_prefixs):
                    raise Exception("Uh oh it seems like you are trying to abuse my code.. please stop.")
                raise Exception(f"'{command}' Does not exsist, please look at [*DOCUMENTATION*] or do 'help' to see commands.") 
    # Two excepts one to catch ctrl+c and the other for all other errors
    except KeyboardInterrupt:
        quit()
    
    
    # main bug catcher
    # ------------------------------------------------------------------------------------------------------------
    except Exception as exc:
        print(f'An error has occured details below\n{exc}\n\nPress enter to re-open old session')
        if input() == 'debug':  # Allows for live testing and debuging
            eval(input())
        main()
main()