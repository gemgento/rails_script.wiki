[Turbolinks](https://github.com/rails/turbolinks) is a great way to increase site performance since assets aren't loaded everytime and only the body of the page is refreshed.  Another bonus is being able to transition between pages.  Using the following ```Transitions``` class, we can hook into the ```page:fetch``` and ```page:change``` TurboLinks callbacks in order to provider a fade out/in transition.

We are using CSS3 animations provided by - http://daneden.github.io/animate.css/
```
# app/assets/javascripts/base.js.coffee
window.App ||= {}
class App.Base

  constructor: ->
    App.transitions = new Element.Transitions
    return this
```
```
window.Element ||= {}
class Element.Transitions

  constructor: ->
    $(document).on 'page:change.transition', ->
      $(window).trigger 'resize'

    $('a').on 'click.transition', ->
      console.log 'here'
      $(document).on 'page:fetch.transition', ->
        $('body').addClass('animated fadeOut').one 'webkitAnimationEnd mozAnimationEnd MSAnimationEnd oanimationend animationend'

      $(document).on 'page:change.transition', ->
        $('body').addClass('animated fadeIn').one 'webkitAnimationEnd mozAnimationEnd MSAnimationEnd oanimationend animationend', ->
          $(this).removeClass('animated fadeOut fadeIn')
          return

      return

    return
```
