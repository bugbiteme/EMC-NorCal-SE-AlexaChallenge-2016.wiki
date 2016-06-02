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