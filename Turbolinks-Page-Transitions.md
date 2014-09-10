```
# app/assets/javascripts/base.js.coffee
window.App ||= {}
class App.Base

  constructor: ->
    new App.Transitions
    return this

# app/assets/javascripts/transitions.js.coffee
window.App ||= {}
class App.Transitions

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
