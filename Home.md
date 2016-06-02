Welcome to the EMC-NorCal-SE-AlexaChallenge-2016 wiki!

# How to get your skill up and running on the Amazon Echo:

1. Log into the [AWS Management console](https://console.aws.amazon.com/console/home?region=us-east-1)

2. Select Lambda. Make sure that you’re in the N. Virginia region, as Alexa Skills are currently only supported there (the setting for this is in the upper right of the console page). 

3. On the next page, click on the big button that says “Create a Lambda function.”

4. Amazon provides you with a number of blueprints that you can use to build your Lambda function and, since we’re going to be building an Alexa skill, select `alexa-skills-kit-color-expert`.

5. The event source type should have pre-selected `Alexa Skills Kit`. If not, select that and move on the next section. Give your function a name and a description (this is just for you, so name it something memorable). Leave the code that’s in there. We’ll come back and replace it later.

6. The handler we want to keep as `index.handler`. What this means is that Lambda is going to look for an exported function named handler inside of a file named `index.js`.

7. For the execution role, select "Basic execution role". In the window that pops up, just go ahead and click “Allow.” You can then leave the memory and timeout settings the same before moving on to the next screen, reviewing everything and clicking on “Create function.”

8. On the next page, you should see on the right-hand side a string that starts off with “arn:” and ends with your function name. Note (copy) this, because we’ll need it in our next step (in my case it is `arn:aws:lambda:us-east-1:439800815305:function:ibQueryFunction`).

9. The next thing we want to do is set up our Alexa Skill. Start by going to the [Alexa Console](https://developer.amazon.com/edw/home.html#/) and logging in. On the next page, select "Alexa Skills Kit"

10. On the next page, select “Add a New Skill.” This will take you to a page where you can name your skill (which will be shown in the Echo app) (`EMC Install Base`), create your invocation name (what users will say to start your skill) (`emc install base`), and the endpoint that we got when we created our Lambda function.

11. We’re going to name our skill **EMC Install Base** and use **emc install base** for our invocation name. Add your Lambda function endpoint and submit the form.

12. The next screen asks us for our intent schema and sample utterances. The intent schema is JSON that defines our intents (the actions that user can take within our skill) and slots (our arguments within a given intent). The sample utterances are example invokations of our skill. It provides the Echo backend a guide to how the user will interact with our skill.:

Look at `intents.json` to see our intent schema:
{
  "intents": [
    {
      "intent": "GetNextBusIntent",
      "slots": [
        {
          "name": "bus",
          "type": "NUMBER"
        }
      ]
    },
    {
      "intent": "HelpIntent",
      "slots": []
    }
  ]
}

13. This defines two intents. The first is the GetNextBusIntent with a type of NUMBER. The other types available are DATE, TIME, DURATION, and LITERAL. The first three are straight-forward and LITERAL is just everything else. The second intent has no slots and will be available for users to ask for help on our skill.

See sample_utterances.txt:

