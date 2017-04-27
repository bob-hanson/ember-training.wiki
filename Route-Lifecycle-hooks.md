These are the main hooks of interest.
`
      
      beforeModel: function (transition) {
        // any state you want in place before the model is initialized, 
        // this is called before any model promises are resolved
        // also could be used to conditionally prevent access to a route by throwing transition.abort
      },

      model: function (params, transition) {
        // setup the model for the current segment, if a model was provided by the transition via link-to etc.. 
        // this hook gets skipped. 
      },

      setupController: function (controller, model) {
        // set additional properties on the controller, or override it’s content.
      },

      afterModel: function (model, transition) {
        //anything that may need to reference a model
      },



      actions: {

        willTransition: function () {
          //can be used to prevent a transition on make sure some state is ready for the next route
        }, 
 
        didTransition: function () {
          //can be used to do teardown and cleanup, or call state management hooks
        }
      }