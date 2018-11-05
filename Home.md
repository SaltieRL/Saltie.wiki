## Welcome to the Saltie wiki!

_This documentation might see other changes in the near future, anyways here is Saltie's Wiki For Ya ;)._

## [Setup Instructions](https://github.com/SaltieRL/Saltie/wiki/Setup)
## [Running Instructions](https://github.com/SaltieRL/Saltie/wiki/Setup#running-instructions)

### Ideology, and Goals

Our purpose is to make an open-source framework to enable the creation of Rocket League bots using machine learning. Feel free to download the repository and test it yourself, but never republish it without permission of the owner! This framework uses the features of RLBot to get its inputs and give its outputs. As there is no consensus as to the best way to train a machine learning bot for Rocket League, multiple avenues are currently being explored.

On this wiki you can find info about the framework, instructions for how to set up your own bot, some information about the inputs from the bot, and later on probably a lot more!
## Documentation
### How our bot learns

This bot mainly learns through mimicry. It learns to play Rocket League by learning to output the same controls as other bots. Thus, we record games where other bots play against each other to obtain sufficient training data. Recording games also makes the data easier to manipulate (such as if new features were made based on existing ones). Instead of having one game running in realtime, Saltie trains on multiple games simultaneously, hugely improving its learning capacities.

If you want to train in a reinforcement manner, Saltie's framework provides a good start for integration with RLbot. Supervised learning is the current priority because it gives us a baseline, from which the bot can start improving itself.

To read this wiki, (inXS212) recommend starting from the [Agents_doc](Doc_Agents), then [ModelHolder_doc](Doc_ModelHolder), (still in development)

### Brief root presentation

The [agents folder](https://github.com/SaltieRL/Saltie/tree/master/agents) contains bots that uses different types of configurations.
All the code used by the Saltie bots are stored in the [example folder](https://github.com/SaltieRL/Saltie/tree/master/examples).

We developed a Framework in the [framework folder](https://github.com/SaltieRL/Saltie/tree/master/examples), for the bots to base their code onto, unifying the examples would allow for simpler management.

The [swarm_trainer folder](https://github.com/SaltieRL/Saltie/tree/master/swarm_trainer) contains a trainer that is made for training a model from multiple data stream(a swarm of agent).

The [test folder](https://github.com/SaltieRL/Saltie/tree/master/test) is used by the latest developers to experiment with recent changes.

The [trainer folder](https://github.com/SaltieRL/Saltie/tree/master/trainer) contains trainers that trains a model on a data set.

Everything else is related to [RLBot](https://github.com/RLBot/RLBot), give it a look.