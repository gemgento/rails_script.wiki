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
# app/assets/javascripts/elements/transitions.js.coffee
window.Element ||= {}
class Element.Transitions

  constructor: ->
    $(document).on 'page:change', ->
      $(window).trigger 'resize'

    $('a').on 'click', ->
      $(document).on 'page:fetch', ->
        $('.main').addClass('animated fadeOut').one 'webkitAnimationEnd mozAnimationEnd MSAnimationEnd oanimationend animationend', ->
          $(this).removeClass('animated fadeOut')
          return

      $(document).on 'page:change', ->
        $('.main').addClass('animated fadeIn').one 'webkitAnimationEnd mozAnimationEnd MSAnimationEnd oanimationend animationend', ->
          $(this).removeClass('animated fadeIn')
          return

      return

    return
```
