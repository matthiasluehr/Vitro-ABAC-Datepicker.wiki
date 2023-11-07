# About

A small patch introducing 2 new classes 

 * HTML5DateTimeVTwo.java
 * HTML5DatepickerValidator.java

and one new freemarker template

 * /webapp/src/main/webapp/templates/freemarker/edit/HTML5DateTime.ftl

*HTML5DateTimeVTwo.java* is derived from *DateTimeWithPrecisionVTwo.java*. The most important thing
that changed is the use of the new template that is using the datepicker input element.

What's to be done
  * support for different precisions (at least date and yea - year input could be realised by using the number input type)
  * doing validation properly

In the related VIVO branch the AddPresenterRoleToPerson generator is modified and is using this new class - validation is just left aside completely.

