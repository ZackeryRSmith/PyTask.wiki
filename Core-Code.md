** I'm trash at documentation and naming things so Core Code is what you have to deal with

The core code is the command handler as I like to call it. This is the code that takes an input and converts it to a function call. That is how the command system works. Here is a explanation on how that very code works.
`
`            try:                                                                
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
                # Before you look down upon me for this line of code, just know I can't think or find any other "good" way to convert a string into a 
                eval(str(command)+str(f'({flags})'))                            
            else:                                                               
                if command.startswith(disallowed_command_prefixs):              
                    raise Exception("Uh oh it seems like you are trying to abuse my code.. please stop.")
                raise Exception(f"'{command}' Does not exsist, please look at [*DOCUMENTATION*] or do 'help' to see commands.")`