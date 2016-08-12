# Let's add "print text" button to our app
## Creating "Print" template
Under your *www* directory, you will notice *templates* directory.
This is the directory where each individual HTML template gets saved.
You will notice that there is an HTML file named, "print.html".
Open this file.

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