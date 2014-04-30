We recommend using [Heroku](http://wwww.heroku.com) to get your prototype online. It's simple and fast to deploy new versions as you work.

### 1) If you're new to Heroku, get an account and install their toolbelt

Follow the guide here - DO NOT follow step 4 'Deploy an application', we have done most of that work for you.

https://devcenter.heroku.com/articles/quickstart

### 2) Deploy for the first time

In the folder of your prototype, run:

`heroku apps:create [name] --region eu`

You can skip the '--region eu' part if you're not in Europe.

[name] will be the address of your prototype online. For example if you run:

`heroku apps:create my-prototype --region eu`

Your prototype would then be available online at [http://my-prototype.herokuapp.com](#)

### 3) Deploy changes

If you make a change to your prototype, commit your changes as usual, then simply run:

`git push heroku`

to push your changes to Heroku
