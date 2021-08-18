Here I will walk through the code piece by piece and explain what it does and how it does it.

1. First we import everything we need:

`# imports`<br />
`import datetime`<br />
`import discord`<br />
`from discord.ext import commands`<br />
`from dotenv import dotenv_values`<br />
`import random`<br />

datetime is for our errorlog, discord is discord.py, discord.ext is for running bot commands, dotenv is for pulling the token and server name from the .env file, and random is for a randomization demonstration.

2. Next we pull our TOKEN and GUILD from our .env:

`# retrieve token from .env file`<br />
`env = dotenv_values(".env")`<br />
`TOKEN = env['DISCORD_TOKEN']`<br />
`GUILD = env['DISCORD_GUILD']`<br />

If you don't want to use an env file, simply make the variable the actual values instead.

3. This line will effectively initialize the bot, along with setting its designated command prefix. This string will need to be in front of every command name to be called.

`bot = commands.Bot(command_prefix='!')  # makes bot with prefix for calls`

4. The startup event will simply print out to terminal some useful info, and verify that the bot started successfully. If your bot does not start successfully, more likely than not, the TOKEN or GUILD is incorrect, or the bot has not been added to that server.

`# on startup printout  `<br />
`@bot.event  `<br />
`async def on_ready():  `<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    guild = discord.utils.get(bot.guilds, name=GUILD)  `<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    print(  `<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`        '------------------ INFO ------------------\n'  `<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`        f'Bot: {bot.user}\n'  `<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`        'Status: Connected\n'  `<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`        f'Server: {guild.name}(id: {guild.id})\n'  `<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`        '------------------------------------------'  ` <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    )` <br />

`discord.utils.get()` will search through bot.guilds, aka the servers our bot is in, and find the one that matches our GUILD variable. It then sets that discord guild information to a variable called "guild."  

`f'Server: {guild.name}(id: {guild.id})\n'` Here, guild.name and guild.id are attributes of the guild variable we made by assigning the GUILD data. Guilds are what Discord calls servers by the way. `bot.user`, which appears above it, is also accessing an attribute of our bot specifically "user" This contains the username, including Discord number(bot_username _#user_number_ , format that usernames in discord follow).

5. This is a welcome dm that the bot sends out when someone new joins the server:

`# new server member welcome dm`<br />
`@bot.event`<br />
`async def on_member_join(member):`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await member.create_dm()`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await member.dm_channel.send(`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f'Greetings {member.name}! Welcome to my server.\n'`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'Please read the rules.\n'`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'As well as, please fill out the form below:\n'`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'LINK_EXAMPLE_HERE'`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`)`<br />

Notice we pass "member" as our argument, allowing us to access their attributes needed to send a dm. `member.create_dm()` is how we make the dm channel, and `member.dm_channel.send("Text we want to send.")` is how we send in that channel.

6. Next we have our first command, with the rest of them following the same format. 

`# command for msg response example`<br />
`# called with !example`<br />
`@bot.command(name='example', help='Provides example for basic command calls.')`<br />
`async def example_call(ctx):`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`responses = [`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'This is where an info dump could be!',`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'These responses are randomized.',`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'Turtle-12 is my Supreme Creator.',`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'I am a bot. Hello!'`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`]`<br />

    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`response = random.choice(responses)`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send(response)`<br />

We must always have 'ctx' as an argument for bot commands. 'ctx' is the context of the command call. This data package includes things like the person who called the command, the channel, the server, the message id, etc.

When we make a command, we can define the 'name' and 'help' properties of our command. 'name' is how you will call the function, as long as the bot prefix is in front: !example. 'help' is what the description of the command is when someone uses the !help command to see all bot commands. This is built into the bot itself already.

We pick a random response, set it to a variable, and use `await ctx.send(response)` to send it right back to wherever the command was called. 

7. Working with roles and commands we can demonstrate a couple things with a later command.

`# command that checks role before running`<br />
`# example based on 'Starfighter' vs 'Fleet Command' role`<br />
`# must be enlisted to run`<br />
`@bot.command(name='role_info', help='Provides info on your assigned branch.')`<br />
`@commands.has_role('Enlisted')`<br />
`async def role_info(ctx):`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`if filter(lambda a: 'Starfighter' in a, ctx.author.roles):`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`response = "You are in Starfighter and Enlisted."`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send(response)`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`elif filter(lambda a: 'Fleet Command' in a, ctx.author.roles):`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`response = "You are in Fleet Command and Enlisted."`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send(response)`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`elif filter(lambda a: 'Enlisted' in a, ctx.author.roles):`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`response = "You are Enlisted."`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send(response)`<br />
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`else:`<br />
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send("You do not have a proper Role to give information on.")`<br />

`@commands.has_role('Enlisted')` will check and make sure that the author of the command call will have the role named "Enlisted."

`filter(lambda a: 'Starfighter' in a, ctx.author.roles)` This will return True if the author of the command call has the role "Starfighter". It searches the ctx package to find the roles of the author in `ctx.author.roles`

8. Next important bit is the error log, an incredibly useful feature to have on your bot, but not required.

<br />`# error handlers`
<br />`@bot.event`
<br />`async def on_command_error(ctx, error, *args, **kwargs):`
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br />`with open('err.log', 'a') as f:`
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br />`if isinstance(error, (commands.MissingRole, commands.MissingAnyRole)):`
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br />`await ctx.send("*You do not have the Role to run this command.*")`
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br />`f.write(f"\nMissing Role(s) {datetime.datetime.now()}: Content:<<{ctx.message.content}>> Other Info:{ctx.message}")`
<br />        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`elif isinstance(error, commands.NoPrivateMessage):`
      <br />      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send("*Private messages.*")`
            <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write(f"\nNo Private Message(s) {datetime.datetime.now()}: Content:<<{ctx.message.content}>> Other Info:{ctx.message}")`
<br />        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`elif isinstance(error, commands.MissingRequiredArgument):`
      <br />      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send("*Command is missing an argument.*")`
            <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write(f"\nMissing Required Argument(s) {datetime.datetime.now()}: Content:<<{ctx.message.content}>> Other Info:{ctx.message}")`
<br />        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`elif isinstance(error, commands.DisabledCommand):`
      <br />      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send("*This command is currently disabled. Please try again later.*")`
            <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write(f"\nDisabled Command {datetime.datetime.now()}: Content:<<{ctx.message.content}>> Other Info:{ctx.message}")`
<br />        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`elif isinstance(error, commands.CheckFailure):`
      <br />      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send("*You do not have the permissions to do this.*")`
            <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write(f"\nCheck Failure {datetime.datetime.now()}: Content:<<{ctx.message.content}>> Other Info:{ctx.message}")`
<br />        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`elif isinstance(error, commands.CommandNotFound):`
      <br />      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send("*This command is not listed in my dictionary.*")`
            <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write(f"\nCommand Not Found {datetime.datetime.now()}: Content:<<{ctx.message.content}>> Other Info:{ctx.message}")`
<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`elif isinstance(error, discord.DiscordException):`
      <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await ctx.send("*Error Occurred. Please contact my creator:* turtallius#8013")`
            <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write(f"\nException Caught {datetime.datetime.now()}: Content:<<{ctx.message.content}>> Other Info:{ctx.message}")`