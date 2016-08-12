# Let's add "print text" button to our app
## Creating "Print" template
Under your *www* directory, you will notice *templates* directory.
This is the directory where each individual HTML template gets saved.
You will notice that there is an HTML file named, "print.html".
Open this file.

Following chunk of code will create a button that will print out your input.
Find the "Print form section" on the *print.html* file and copy and paste the below code.

```bash
<form>
 <div ng-controller="print">
  <ion-list>
    <label class="item item-input">
       <span class="input-label" ng-show="show_content"> {{ printedText }} </span>
	<input type="text" placeholder="Type your text" ng-model="printedText">
    </label>
	<button type="submit" class="button button-stable button-block" ng-click="print()">Press to Print</button>
   </ion-list>  
 </div>
</form>
```

## Does it appear on your app?
Save the *print.html* file and run the app.
```bash
$ ionic serve
```

Do you see any changes?


## You will need to modify the Javascript file

You won't see any changes since the template is not connected with the JS file.
Let's go to *www > js* and open *app.js* file.
Under *.config* in line 36, you will notice some pattern. 
It looks like *.state* has something to do with routing the app to the HTML templates.
Yes, this is where you will add a chunk of code to connect *print.html* template.
Add the following code below the last *.state* and get rid of the semi colon (*;*) of .state('reset') 

```bash
.state('print', {
  //   url:'/print',
  //   templateUrl: 'templates/print.html',
  //   controller: 'print'
  // });
```

## Does it work?

Let's run the app 

```bash
$ ionic serve
```





