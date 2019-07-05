# Welcome module 
_Status: Planned_

The Welcome module main component is the ``#welcome-channel`` which is used to provides step-by-step instructions for new members setting their pokenav profile.

This is how the process goes:
1) New user join the server and is given a ``@Apprentice`` role, mods are notified of a new member and the bot mention the member in the ``#welcome-channel`` asking to send a screenshot of his Trainer profile to set his team.

2) When the team is set by pokenav, the bot will ask for the total xp and confirming with the user his current trainer level. Once done, it will ask for a trainer code.

3) The last step was the trainer code, the member will be given a ``@confirmed`` role and lose the ``@Apprentice`` role. There will be a welcome message in the channel of your choice given basic information.

## Admin commands

* ``$setup welcome-channel #channel`` - Set the channel (or create a new one?)
* ``$setup welcome-message`` - Will prompt for customizable text fields (or reset to default) Available with reactions: First welcome message, last welcome message, general-chat welcome message
* ``$switch welcome-steps`` - Will prompt to add or remove steps for the welcome process. Available with reactions: Team, XP, Trainer Code, Favorite, Area
* ``$switch welcome-general`` - Switch on/off the welcome message in the general-chat when a new user is done with his profile.
* ``$switch welcome-save`` - Switch on/off sending the trainer profile and trainer screenshot in the pokenav channel
* ``$switch welcome-clean`` - Switch on/off cleaning the channel after any user is done with his profile (mods can always use the join reaction to clean the channel).