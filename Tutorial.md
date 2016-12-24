# ember-to-do-list

This tutorial is intended for a 🌟  junior 🌟 who is new to Ember.js and would like to build a small application and get introduced to some ember addons. We will be building a to-do list that you can view based on whether the task is complete or incomplete and be able to delete or edit each task.

If at some point you get stuck and want to have the functioning app locally on your machine, simply fork the repo, `cd` into that new directory and do a `npm i && bower i` to install the dependencies. Run `ember s` to build the app, now you should be able to view it by opening a new tab and going to `localhost: 4200`.

As the README states, make sure you have these installed:
Git
Node.js (with NPM)
Bower
Ember CLI
PhantomJS

## create the app

The nice thing about ember is that it generates files for you when you `ember new` so that you don't have to worry about setting up your application structure. What exactly does that mean? Well normally you'd have to create your own tests, create a router, controller, template, download a linter and choose an asset pipeline amongst other things. Instead, Ember is nice to us beginners & takes lots of the guessing out of the picture and sets us up with everything we need to get started including livereload development server- every time you make a change in your file(s) your browser will reload automatically so you don't need to constantly kill & restart your server. If you're curious about what else `ember new` does, I recommend reading the [ember docs](https://guides.emberjs.com/v2.10.0/getting-started/quick-start/). So let's go ahead and create the ember app:

```
ember new to-do-list
```

Each page will have its own route, these routes are mapped in the router. In the router we would refer to our default index route as:

```
<!--- app/router.js ---> 

Router.map(function() {
  this.route('/index', {path: '/'});
});

Note: we don't need to generate an index route because it's already exists so instead of saying `'/index'` with a path of `'/'` we can just leave the router empty because it is implied as the index and it already exists. TL;DR: You can leave the router empty & not specify an index route because it's there already.
```

So now if we visit `localhost: 4200` we should see our index page however we have no template. Let's generate that:

`ember g template application`

Let's add a title and the skeleton for what the app will look like. We know after the title we may want an input that will take what the task is and perhaps when it is due. We'll want to see what those said tasks are and it'd be nice to filter those tasks based on which have been completed using buttons.

Let's copy the boilerplate below into the template. I added some classes that we'll use to add some style when we import Bootstrap.

```
<!--- templates/application.hbs ---> 

<h2 class="text-center">Ember To Do List</h2>
<br>
<div class="container">
  <form>
    <div class="form-group">
      Due:
      Task description: 
      <button class="btn btn-success" type="submit">
        <span class="glyphicon glyphicon-plus"></span>
      </button>
    </div>
  </form>
</div>
<br>
<div class="container">
  <button class="btn btn-primary">All</button>
  <button class="btn btn-primary">Complete</button>
  <button class="btn btn-primary">Incomplete</button>
</div>
<br>
<div class="container">
  <div class="list-group">
      <div class="list-group-item">
        <button class="btn btn-default pull-right"><span class="glyphicon glyphicon-pencil"></span> Edit</button>
        <button class="btn btn-danger pull-right"><span class="glyphicon glyphicon-minus"></span> Remove</button>
      </div>
  </div>
</div>
```
Refresh the page and make sure the title `Ember To Do List` shows up.

## let's see some tasks

We know that when we visit`'/'`- this is the index (or application) route. We should describe our model hook. We want to see some "to dos" or "tasks" in our app. We could add this data in our route but I'd like to use Ember-data and not just push objects onto an array. Instead I want to be able to edit and delete these tasks so it makes sense to move the data out of the route and into its own model:

`ember g model task`

Let's go to that file we created and add properties that a given task object will have. Let's have a `description`, `deadline`, and `isDone` which will evalutate to false by default.

```
<!--- models/task.js ---> 

export default DS.Model.extend({
   description: DS.attr('string'),
   deadline: DS.attr('string'),
   isDone: DS.attr('boolean', { defaultValue: false })
 });
 ```
Our fixture data, the set of tasks we'd like to start off with and their values, would be in our route. But as I mentioned before, I'd like to use Ember data and save these tasks on the "server". I want to see my requests changing when I edit or remove a task. To do this we need to use the [Ember-cli Mirage](https://github.com/samselikoff/ember-cli-mirage) addon to stub out the server since don't really have an API to make requests to. If you're unfamiliar with this concept, Mirage is a client-side server that you can use to build, test your app, and simulates an API server.

Let's go to our terminal and get mirage for our app:

`ember install ember-mirage`

Now let's add the model hook inside the task route. This tells the route what model to render for that route, the output is set as the [model in the controller](https://guides.emberjs.com/v2.10.0/routing/specifying-a-routes-model/). The template doesn't have access to the route but it has access to the model through the controller. 

```
<!--- routes/application.js ---> 

 model() {
     return this.store.findAll('task');
   }
```

This should return all the "task" records from the store. Now we should create our fixture data.

`ember g mirage-fixture tasks`

Copy this dummy data (you can also edit it to personalize it) and paste the objects inside the array of `fixtures/tasks.js`:

```
<!--- fixtures/tasks.js ---> 

 { id: '1',
    description: 'Call car insurance',
    deadline: 'Oct 22',
    isDone: false
  }, {
    id: '2',
    description: 'Finish passport application',
    deadline: 'Oct 29',
    isDone: false
  }, {
    id: '3',
    description: 'Do groceries',
    deadline: 'None',
    isDone: false
  }, {
    id: '4',
    description: 'Laundry',
    deadline: 'ASAP',
    isDone: false
  }
```

Inside of our `mirage/config.js` let's add:

`this.resource('task');`

`Resource` is pretty nifty as it handles `GET`, `PATCH`, `POST`, `PUT`, and `DELETE` for you, you can read more about other mirage shorthands [here](http://www.ember-cli-mirage.com/docs/v0.2.x/shorthands/). Lastly, let's load our fixtures by adding in our `mirage/scenarios/default.js`:

`server.loadFixtures('tasks');`

Let's go back to our template and try to see our tasks. To do this, we'll use helpers to `each` through the model and return each object as `tasks`. We can view each object by referencing it with handlebars as `{{tasks.id}}` and follow suit with description, and deadline.

```
<!--- templates/application.hbs ---> 

<div class="container">
  <div class="list-group">
    {{#each model as |task|}}
      <div class="row">
        <div class="list-group-item col-md-8">
          {{task.id}}:
          {{task.description}}
          <span class="deadline pull-right"><strong>Due:</strong> {{task.deadline}}</span>
        </div>
        <div class="col-md-4">
          <button class="btn btn-default edit"><span class="glyphicon glyphicon-pencil"></span> Edit</button>
          <button class="btn btn-danger remove"><span class="glyphicon glyphicon-minus"></span> Remove</button>
        </div>
      </div>
    {{/each}}
  </div>
</div>
 ```
What that each block is doing is providing the array to loop over, in this case the model and returns each object 'as' a `|variable name|`. The variable name doesn't need to match the name of your object, it can be whatever you feel like referring to in the template. Now we should see a nice list of the tasks we saved in our fixtures file. It might not look pretty and we don't want to spend time wrangling CSS so let's install bootstrap so that the classes I added in the boilerplate will render prettier things.
 
 `bower install bootstrap`
 
This will add an `import` in your `ember-cli-build.js`. Paste this to give a little more styling, feel free to change it and make it your own.
 
 ```
 <!--- app/styles/app.css ---> 
 
html,
body {
	margin: 0;
	padding: 0;
}

button {
	margin: 0;
	padding: 0;
	border: 0;
	background: none;
	font-size: 100%;
	vertical-align: baseline;
	font-family: inherit;
	color: inherit;
	-webkit-appearance: none;
	/*-moz-appearance: none;*/
	-ms-appearance: none;
	-o-appearance: none;
	appearance: none;
}

body {
	font: 14px 'Helvetica Neue', Helvetica, Arial, sans-serif;
	line-height: 1.4em;
	background: #eaeaea;
	color: #4d4d4d;
	width: 550px;
	margin: 0 auto;
	-webkit-font-smoothing: antialiased;
	-moz-font-smoothing: antialiased;
	-ms-font-smoothing: antialiased;
	-o-font-smoothing: antialiased;
	font-smoothing: antialiased;
}

div .list-group {
  max-width: 600px;
}

div .list-group-item {
  max-width: 500px;
}

img.zoey {
  width: 29%;
}
 ```
 
## make it do stuff
 
Alright, let's add some functionality to this app. We can start by adding new tasks to the existing list. To do this, we'll need a `save` method and an input in the template that will capture the user's response. 
 
We can add inputs using helpers in the template and call `save` when the user clicks the submit button. We'll be using a [route-action addon](https://github.com/DockYard/ember-route-action-helper) which lets us bubble up the action to the route. Why am I creating actions in the route and not the controller? Any type of data manipulation like saving or editing an item should happen in the route. Let's install ember-route-action-helper and modify our template. 

`ember install ember-route-action-helper`

Let us update the template's submit button with the save action:

```
<!--- template/application.hbs ---> 

<div class="form-group">
       Due: {{input value=deadline}}
       Task description: {{input value=description}}
       <button {{action (route-action 'save' description deadline)}} class="btn btn-success" type="submit">
         <span class="glyphicon glyphicon-plus"></span>
       </button>
 </div>

```

Now whatever the user types in the first input will be assigned to the deadline variable just like description. Now let's add a save action to the controller:

```
<!--- routes/application.js ---> 

actions: {
    save(description, deadline) {
      this.get('store').createRecord('task', {
        description,
        deadline
      }).save();
    }
```

This save method takes a description and deadline as arguments. A record is created in the store which takes the store, task, we pass the arguments as the second parameter and call save. 

While we're at it, let's add the delete functionality. 

```
<!--- routes/application.js ---> 

 delete(task) {
      task.deleteRecord();
      task.save();
    }
```

This delete function takes a `task` as an argument and calls the `deleteRecord` method on that object. We want to make sure those record changes are reflected back up in the server so we can't forget to call `save` on that task. If you add a new task, you should see it appear in your list and clicking the Remove button on any task should delete it. Now we can update our delete button in the template so that it triggers the delete action:

```
<!--- templates/application.hbs ---> 

 <button class="btn btn-danger remove" {{route-action 'delete' task}}><span class="glyphicon glyphicon-minus"></span> Remove</button>
```
 

## filtering tasks

We want to use those buttons that filter tasks based on their completion. We can use helpers again in the template to assign these actions to the buttons. The buttons were already included in the boilerplate so all you should be adding are the handlebars `{{}}` and actions after the class. 

```
<!--- templates/application.hbs ---> 

<div class="container">
  <button class="btn btn-primary" {{action 'showAll'}}>All</button>
  <button class="btn btn-primary" {{action 'showCompleted'}}>Complete</button>
  <button class="btn btn-primary" {{action 'showIncomplete'}}>Incomplete</button>
</div>
```

We can add these actions but let's hold off on creating them:

```
<!--- controllers/application.js ---> 

showAll() {
     
},
showCompleted() {
     
},
showIncomplete() {
      
}
```

Before we can complete these actions, we need to be able to mark a task as completed since they're incomplete by default. We can add a checkbox next to each task which when clicked, marks the task as complete. Before we add the checkbox, let's install the [ember-one-way-controls addon](https://github.com/DockYard/ember-one-way-controls) so that when the input changes, this data is not only reflected in the DOM but it triggers the update action so that the value is updated.

`ember install ember-one-way-controls`

Let's add this checkbox to our template:

```
<!--- template/application.hbs ---> 

<div class="list-group-item col-md-8">
          {{one-way-checkbox checked=task.isDone update=(action (route-action 'toggleTask' task))}}
          {{task.id}}:
          {{task.description}}
          <span class="deadline pull-right"><strong>Due:</strong> {{task.deadline}}</span>
</div>
```

We need to create an action `'toggleTask'` which will update the `isDone` property when the checkbox is clicked. Since we are making data changes, we should create this action in the application route, not the controller. While we're at it, let's move our save and delete methods in there as well below the model hook.

```
<!--- routes/application.js ---> 

actions: {
    save(description, deadline) {
      this.get('store').createRecord('task', {
        description,
        deadline
      }).save();
    },
    delete(task) {
      task.deleteRecord();
      task.save();
    },
    toggleTask(task) {
      let isDone = task.get('isDone');
      task.set('isDone', !isDone);
      task.save();
    }
  }
```

Now if we select a couple tasks' checkboxes then click on the `Complete`, `Incomplete`, and `All` buttons we can see the tasks filter right before our eyes.

## edit and save tasks
The last bit of functionality will be editing a task and saving it. So let's add an edit button above the delete button with an action we'll call `editTask`:

```
<!--- templates/application.hbs ---> 

 <button class="btn btn-default edit" {{action 'editTask' task}}><span class="glyphicon glyphicon-pencil"></span> Edit</button>
 <button class="btn btn-danger remove" {{action 'delete' task}}><span class="glyphicon glyphicon-minus"></span> Remove</button>
```

When the user clicks on Edit, I want to see the task's input fields with the current values as placeholders. To do this, I'm going to create a nested `edit` route that will take care of returning the selected task. I'm going to render this route within the current index page- this is why I'm choosing to create a nested route. This will be useful later on when I add a route transition ✨ magic.

`ember g route edit`

This will generate the edit template for the route file (also generated) and will include the edit route inside the map function of the router that we can tweak. A unit test is also generated but we won't be discussing testing in this app so you can ignore it for now but test driven development is a crucial subject that requires its own tutorial.

```
<!--- app/router.js ---> 

Router.map(function() {
  this.route('edit', {path: 'edit/:id'});
});
```

In the router we are invoking a `map` method which defines what the URL will look like for that model. Here we are using a dynamic segment, `:id`,  so that we return that specific task and not all the tasks. Clicking edit will transition to this route and the URL will look something like `http://localhost:4200/edit/2`.

The `edit` route should have a model hook that finds and returns the specific task.  Ember will extract the value of the dynamic segment `:id` from the URL and pass it to the model hook as an argument. How in the world is it doing that? Well `params` is an object that we have access to that contains information about the URL, in this case the given `id`.

```
<!--- routes/edit.js ---> 

 model(params) {
    let task = this.store.find('task', params.id);
    return task;
  }
```

If we visit that URL we won't see anything because we haven't decorated the template. In our edit template, we can include a simple title that uses a template helper to display the task number and the inputs to edit. Here we set the placeholders to current description and date.

```
<h3>Edit Task {{task.id}}</h3>
<br>
  <form>
    <div class="form-group">
      Due: {{input value=deadline placeholder=task.deadline}}
      Task description: {{input value=description placeholder=task.description}}
      <button {{action 'save' description deadline}}class="btn btn-primary" type="submit">Save
      </button>
    </div>
  </form>
```

Instead of going to a completely new page for the edit route, I'm going to render the edit template underneath the current list of tasks- as mentioned earlier, this is why we created a nested route. You render a nested route in the template using `{{outlet}`:

```
<!--- templates/application.hbs --->

<div class="container row">
  <div class="col-md-6">
    {{outlet}}
  </div>
```

The template doesn't have access to the model but it does through the controller's `model` property. In the edit controller we need to define our model by aliasing `task` to the `model` property. Whatever changes `task` incurs will be reflected on `model`.

```
<!--- controller/edit.js ---> 

task: Ember.computed.alias('model')
```

Underneath `showAll`, we can define `editTask` which will transition to the `edit` route so we can see the edit template. It will take a task an argument and use the task's id as the second parameter of `transitionToRoute`:

```
<!--- controller/application.js ---> 

 editTask(task) {
      this.transitionToRoute('edit', task.get('id'));
    }
```

After we edit a task, we want the save button to not create a new record but to update the existing task's description and deadline. Afterwards we invoke the save method and transition to the parent route so we don't remain in the edit page.

```
<!--- routes/edit.js --->

actions: {
    saveEdit(model, description, deadline) {
      model.setProperties( {
        description,
        deadline
      });
      model.save().then(() => this.transitionTo('application'));
    }
  }
```

## some fancy touches (liquid fire & zoey) 
This part is optional but it's fun to personalize an app. I added a div underneath my form for Zoey. You can add a different Zoey or Tomster :hamster: by visiting this site and finding the one for your city: http://emberjs.com/tomster/ Make sure you save the image inside an `image` or `img` folder inside of public and use that path for your image source in the template:

```
<!--- templates/application.hbs ---> 

<div class="container row">
  <div class="col-md-6">
    {{outlet}}
  </div>
  <div class="col-md-6">
    <img class="zoey" src="../imgs/austin-zoey.png">
  </div>
</div>
```

Finally, I use an addon called [liquid-fire](https://github.com/ember-animation/liquid-fire) 🔥 to add some effects in between route transitions. First we install:

`ember install liquid-fire`

Then inside our `app` folder we will create a file called `transitions.js` and describe our route transitions:

```
<!--- app/transitions.js --->

export default function(){
  this.transition(
    this.fromRoute('index'),
    this.toRoute('edit'),
    this.use('crossFade', {duration: 2000})
  );
  this.transition(
    this.fromRoute('edit'),
    this.toRoute('index'),
    this.use('toUp', {duration: 2000})
  );
}
```

Check out the documentation to change the transitions to something else other than `crossFade` and `toUp`. You can also change the `duration` or remove it altogether so `this.use` only has one parameter.

Lastly we change `{{outlet}}` to `{{liquid-outlet}}`. 

```
<!--- templates/application.hbs --->

<div class="container row">
  <div class="col-md-6">
    {{liquid-outlet}}
  </div>
```

💥 💥 Boom! We got some groovy effects. Pretty simple right? I hope you enjoyed this tutorial and if you have any questions, comments, concerns or you find a bug- feel free to file an issue or reach out to me on twitter @stefriera. 

If you're not tired yet- below I'll explain how you can easily deploy your app!

***

## 🚀 deployment 

I used [Pagefront](https://docs.pagefronthq.com/) which is AWESOME for deploying Ember apps. Why? Because it's straightforward and quick. In your terminal you'll have to install the Pagefront CLI and include the name of your app, I called mine `ember-todo`.

```
ember install ember-pagefront --app=YOUR_APP_NAME
```

If you have a custom domain you want your app to reside in then keep following the steps below, if not, your last step will be to run `ember deploy production` and visit the URL. 👌 

Navigate to apps or `https://dashboard.pagefronthq.com/apps` and click on `Add` inside Custom Domains. Copy that code they provide and head over to your domain provider. Sign in to your domain provider and go to your domain settings or details- you should be able to see all your domain records. 

Here you'll add a record. I added a `CNAME` record with the `host` as `todo` and it points to the code we copied from Pagefront, past this under `Value` and save it. That's all you'll have to do from the domain's end, so if you head back to Pagefront, you should see your app is still 'working'- this stage my take a while so just sit back and let it do its thing. 

When it's finished, it will have a green checkmark next to the name. If you'd like to check out the documentation for adding custom domains you can find it [here](https://docs.pagefronthq.com/guide/custom-domains.html).

Lastly, to deploy the app, run in the terminal `ember deploy production`. Double check that the custom domain you provided sends you to the right place with your badass app.