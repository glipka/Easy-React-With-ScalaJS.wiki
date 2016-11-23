# Welcome to the Easy-React-With-ScalaJS wiki!
## package 
* com.glipka.easyReactJS.react
* com.glipka.easyReactJS.react.xml                  // contains some annotations
* com.glipka.easyReactJS.react.jsx 
* com.glipka.easyReactJS.reactBootstrap
* com.glipka.easyReactJS.reactRedux 
* com.glipka.easyReactJS.reactRouter 
* com.glipka.easyReactJS.redux
* com.glipka.easyReactJS.reduxForm 

## Samples 
sample application with reactRouter,ReduxForm  https://github.com/glipka/easyReactWithScalaJSSample1

sample application with reactRouter,reactBootstrap  https://github.com/glipka/easyReactWithScalaJSSample2 

sample application ajax and griddle-react  https://github.com/glipka/easyReactWithScalaJSSample3


## References 
1. ReactJs Definitions are derived from  https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/react/react.d.ts 
1. ReactRouter Definitions are derived from https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/react-router/react-router.d.ts
1. Redux Definitions are derived from  https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/redux
1. ReduxForm Definitions are derived from  https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/redux-form
1. ReactRedux Definitions are derived from  https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/react-redux/react-redux.d.ts 
1. ReactBootstrap Definitions are derived from  https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/react-bootstrap/react-bootstrap.d.ts

## content of sbt file 
``````
lazy val root = (project in file(".")).enablePlugins(ScalaJSPlugin,SbtWeb)
name := "easyReactWithScalaJSSample1"
version := "0.1-SNAPSHOT"
scalaVersion := "2.11.8"

scalaJSOutputMode := org.scalajs.core.tools.javascript.OutputMode.ECMAScript6
 
val immutable = "org.webjars.npm" % "immutable" % "3.8.1" / "3.8.1/dist/immutable.js"    minified "immutable.min.js"

val scalaXml = "org.scala-lang.modules" %% "scala-xml" % "1.0.3"
val scalaReflect = "org.scala-lang" % "scala-reflect" % "2.11.8"
val macroParadisePlugin = compilerPlugin("org.scalamacros" % "paradise" % "2.1.0" cross CrossVersion.full)
val reactjs = "org.webjars.npm" % "react" % "15.3.2" / "dist/react-with-addons.js" commonJSName "React"  minified "react-with-addons.min.js"  
val reactRedux = "org.webjars.npm" % "react-redux" % "4.4.5" / "react-redux.js" minified "react-redux.min.js" dependsOn ("dist/react-with-addons.js","redux.js","react-dom.js")
val redux = "org.webjars.npm" % "redux" % "3.6.0" / "redux.js" minified "redux.min.js"   
val reduxForm ="org.webjars.npm" % "redux-form" % "6.2.0" / "redux-form.js"   minified "redux-form.min.js"  dependsOn ("react-redux.js") // 6.0.5
val reactBootstrap ="org.webjars.npm" % "react-bootstrap" % "0.30.6" / "react-bootstrap.js" minified "react-bootstrap.min.js" dependsOn  ("dist/react-with-addons.js","react-dom.js")
//val reactRouterBootstrapxxxxx= "org.webjars.npm" % "react-router-bootstrap" % "0.23.1" / "ReactRouterBootstrap.js"  minified "ReactRouterBootstrap.min.js" dependsOn "ReactRouter.js"
// react-router" % "4.0.0-2" 2.8.1
val reactRouter= "org.webjars.npm" % "react-router" % ""4.0.0-alpha.6" / "react-router.js"  minified "react-router.min.js" dependsOn ("dist/react-with-addons.js","react-dom.js")
val reactDom= "org.webjars.npm" % "react-dom" % "15.3.2" / "react-dom.js"         commonJSName "ReactDOM" minified "react-dom.min.js"   dependsOn "dist/react-with-addons.js"


unmanagedBase <<= baseDirectory { base => base / "libs" }


libraryDependencies ++= Seq(
    "org.scala-js" %%% "scalajs-dom" % "0.9.1",
    "com.lihaoyi" %%% "utest" % "0.3.0" % "test",
	scalaXml, 
	scalaReflect,
    macroParadisePlugin 
)
jsManifestFilter := {
  import org.scalajs.core.tools.jsdep.{JSDependencyManifest, JSDependency}

  (seq: Traversable[JSDependencyManifest]) => {
    seq map { manifest =>

      def isOkToInclude(jsDep: JSDependency): Boolean = {
        println(s"jsDep=>$jsDep")
        jsDep.resourceName != "immutable.js"  &&  jsDep.resourceName != "react-with-addons.js"  
      }

      new JSDependencyManifest(
        origin = manifest.origin,
        libDeps = manifest.libDeps filter isOkToInclude,
        requiresDOM = manifest.requiresDOM,
        compliantSemantics = manifest.compliantSemantics
      )
    }
  }
}

 
 // 
jsDependencies ++= Seq(
immutable,redux,reactjs,reactDom,reactRouter,reactBootstrap,reactRedux ,reduxForm    
)

 //persistLauncher in Compile := true

 mainClass in Compile := Some("examples.basicRouter.containers.Index")
logLevel := Level.Info

``````

## Annotation XmlToCreatElement 
* XmlToCreatElement uses Scala XML and generates reactjs createElement 
* import react.xml.XmlToCreatElement


Code Example 
``````
 @XmlToCreatElement(true)
  val wizardFormThirdPage: js.Function = (props: js.Dynamic) =>
    <form onSubmit={ props.handleSubmit }>
      <div>
        <label>Favorite Color</label>
        <Field name="favoriteColor" component={ favoriteColor }/>
      </div>
      <div>
        <label htmlFor="employed">Employed</label>
        <div>
          <Field name="employed" id="employed" component="input" type="checkbox"/>
        </div>
      </div>
      <div>
        <label>Notes</label>
        <div>
          <Field name="notes" component="textarea" placeholder="Notes"/>
        </div>
      </div>
      <div>
        <button type="button" className="previous" onClick={ props.previousPage }>Previous</button>
        <button type="submit" disabled={ props.pristine || props.submitting }>Submit</button>
      </div>
    </form>
``````



And the generated Code is 
`````` 
val wizardFormThirdPage: js.Function = ((props: js.Dynamic) ⇒ { { React.createElement("form", js.Dynamic.literal.apply(scala.Tuple2("onSubmit", props.handleSubmit)), React.createElement("div", js.Dynamic.literal.apply(), React.createElement("label", js.Dynamic.literal.apply(), "Favorite Color"), React.createElement(Field, js.Dynamic.literal.apply(scala.Tuple2("component", favoriteColor), scala.Tuple2("name", "favoriteColor")))), React.createElement("div", js.Dynamic.literal.apply(), React.createElement("label", js.Dynamic.literal.apply(scala.Tuple2("htmlFor", "employed")), "Employed"), React.createElement("div", js.Dynamic.literal.apply(), React.createElement(Field, js.Dynamic.literal.apply(scala.Tuple2("component", "input"), scala.Tuple2("type", "checkbox"), scala.Tuple2("id", "employed"), scala.Tuple2("name", "employed"))))), React.createElement("div", js.Dynamic.literal.apply(), React.createElement("label", js.Dynamic.literal.apply(), "Notes"), React.createElement("div", js.Dynamic.literal.apply(), React.createElement(Field, js.Dynamic.literal.apply(scala.Tuple2("placeholder", "Notes"), scala.Tuple2("component", "textarea"), scala.Tuple2("name", "notes"))))), React.createElement("div", js.Dynamic.literal.apply(), React.createElement("button", js.Dynamic.literal.apply(scala.Tuple2("onClick", props.previousPage), scala.Tuple2("type", "button"), scala.Tuple2("className", "previous")), "Previous"), React.createElement("button", js.Dynamic.literal.apply(scala.Tuple2("disabled", props.pristine.$bar$bar(props.submitting)), scala.Tuple2("type", "submit")), "Submit"))) } })
``````
##Creation of a Custom Component 
* import react._
* Custom component extends React Component  
* we can override methods (componentWillMount, ComponentDidMount, componentWillReceiveProps, ...) 
* we override render method to display results
* State is defined as ScalaJSDefined Object 
* Events are defined as js.Function, so we can use the bind method (like in javascript) 
* dumb components may be coded as js.Function or custom components 


###Example of a Component
`````` 
@js.native
trait JSPropsFriendInput extends js.Object {
  def key: UndefOr[String] = js.native
  def ref: UndefOr[js.Function] = js.native
  def children: PropsChildren = js.native
  val addFriend : js.Function1[String,Any]=js.native
  

}

@ScalaJSDefined
class JSStateFriendInput extends js.Object {
  var name = ""

}

@ScalaJSDefined
class AddFriendInput(val props: JSPropsFriendInput) extends Component[JSPropsFriendInput, JSStateFriendInput](props) {
   val name1: String=""
  override def componentWillMount: Unit = {
    setState(new JSStateFriendInput{ // on renseigne le stat 
       name=name1
    })
    
  }
  override def componentDidMount: Unit = {}
  override def componentWillReceiveProps(nextProps: JSPropsFriendInput, nextContext: js.Any) {}
  val handleChange:js.Function =(e:Event ) => {
     setState(new JSStateFriendInput{  
        name = e.target.valueOf().asInstanceOf[HTMLInputElement].value
    })
  }
     

 val handleSubmit :js.Function =(e:Event ) => {
     val value = e.target.valueOf().asInstanceOf[HTMLInputElement].value.trim
     ...... 
}
   
  @XmlToCreatElement(true)
  override def render(): Any = {
     <input
        type="text"
        autoFocus="true"
        placeholder="Type the name of a friend"
        value={this.state.name}
        onChange={this.handleChange.bind(this)}
	onKeyDown={this.handleSubmit.bind(this)} 
      />
  }

} 
`````` 

###Example of a dumb Component coded as a js.Function
`````` 
 @XmlToCreatElement(true)
  val favoriteColor: js.Function = (props: js.Dynamic) => {
    <div>
      <select onFocus={ (evt: js.Any) => props.input.onFocus } onDrop={ (evt: js.Any) => props.input.onDrop(evt) }       onDragStart={ (evt: js.Any) => props.input.onDragStart(evt) } onBLur={ (evt: js.Any) => props.input.onBlur(evt) } onChange={ (evt: js.Any) => props.input.onChange(evt) }>
        <option value="">Select a color...</option>
        { colors.map(valeur => <option value="{valeur}">{ valeur }</option>) }
      </select>
      { <span>{ props.meta.error }</span> }
    </div>

  }
  @XmlToCreatElement(true)
  val wizardFormThirdPage: js.Function = (props: js.Dynamic) =>
    <form onSubmit={ props.handleSubmit }>
      <div>
        <label>Favorite Color</label>
        <Field name="favoriteColor" component={ favoriteColor }/>
      </div>
      ....
      
  
`````` 
## ReactRouter 
object ReactRouter contains instances of native objects (Router, Route, Link, history, ...)
usage: 

``````
import reactRouter
import reactRouter.ReactRouter._
``````
Documentation of React Router : https://github.com/ReactTraining/react-router
``````
    //    *****  ReactRouter 3.0.0 
    val friendList = connect(mapStateToProps, null, null)(js.constructorOf[FriendListApp])
    // pour les reduxForm, il ne faut pas d'objet connect
    val sampleForm = reduxForm(js.Dynamic.literal("form" -> "sampleForm"))(js.constructorOf[SampleForm])
    .......
    @XmlToCreatElement(true)
    val provider = <Provider store={ store }>
    <Router history={ browserHistory }>
       <Route path="/" component={ App1 }>
         <IndexRoute component={ Home }/>
         <Route path="/repos" component={ Repos }>
             <Route path="/repos/:userName/:repoName" component={ Repo }/>
         </Route>
         <Route path="/json" component={ Json1 }/>
         <Route path="/sampleForm" component={ sampleForm }/>
         <Route path="/submitValidationForm" component={ submitValidationForm }/>
         <Route path="/syncValidationForm" component={ syncValidationForm }/>
         <Route path="/boostrapComponents" component={ BoostrapComponents }>
              <Route path="/boostrapComponents/buttons" component={ Buttons }/>
              <Route path="/boostrapComponents/menus" component={ Menus }/>
              <Route path="/boostrapComponents/modal" component={ ModalSample }/>
              <Route path="/boostrapComponents/tooltips" component={ Tooltips }/>
          </Route>
        </Route>
     </Router>
</Provider>
    ReactDOM.render(provider, document.getElementById("content"));

  }

} 
``````



``````
 @XmlToCreatElement(true)
  override def render(): Any = {
    <div>
      <h1>*** Liste des Applications ***</h1>
      <ul role="nav">
        <li><IndexLink to="/" activeStyle={ red }>Home</IndexLink></li>
        <li><Link to="/boostrapComponents" activeStyle={ red }>BootstrapComponents</Link></li>
      </ul>
      { this.props.children }
    </div>

  }

``````
`````` 
 //  *** Example ReactRouter 4.0.0
  @XmlToCreatElement
    val noMatch:js.Function = (location:  js.Dynamic ) => {   // revoir reactRouter.location
      <div>
        <h3>No match for <code>{ location.location.pathname }</code></h3>
      </div>
    }
     // il faudra tester MatchGroup (pas exporté  pour le moment dans le code js du composant reactROuter)
    
    @XmlToCreatElement(true)
    val provider2 = <Provider store={ store }>
                      <BrowserRouter>
                        <div>
                          <div>
                            <h1>*** samples Redux Form ***</h1>
                            <ul role="nav">
                              <li><Link to="/submitValidationForm" activeStyle={ red }>Redux-Form : submitValidationForm</Link></li>
                              <li><Link to="/syncValidationForm" activeStyle={ red }>Redux-Form : syncValidationForm</Link></li>
                              <li><Link to="/asyncValidateForm" activeStyle={ red }>Redux-Form : AsyncValidateForm</Link></li>
                              <li><Link to="/initializeFromStateForm" activeStyle={ red }>Redux-Form : initializeFromStateForm</Link></li>
                              <li><Link to="/selectingFormValuesForm" activeStyle={ red }>Redux-Form : selectingFormValuesForm</Link></li>
                              <li><Link to="/fieldNormalizingForm" activeStyle={ red }>Redux-Form : fieldNormalizingForm</Link></li>
                              <li><Link to="/fieldArraysForm" activeStyle={ red }>Redux-Form : fieldArrayForm</Link></li>
                              <li><Link to="/wizardForm" activeStyle={ red }>Redux-Form : wizardForm</Link></li>
                              <li><Link to="/griddle" activeStyle={ red }>Griddle</Link></li>
                              <li><Link to="/griddlexx" activeStyle={ red }>Bad Location</Link></li>
                            </ul>
                            <hr/>
                          </div>
                          <div>
                            <Match exactly={ true } pattern="/" component={ home }/>
                            <Match pattern="/submitValidationForm" component={ submitValidationForm }/>
                            <Match pattern="/syncValidationForm" component={ syncValidationForm }/>
                            <Match pattern="/asyncValidateForm" component={ asyncValidateForm }/>
                            <Match pattern="/initializeFromStateForm" component={ initializeFromStateForm }/>
                            <Match pattern="/fieldNormalizingForm" component={ fieldNormalizingForm }/>
                            <Match pattern="/wizardForm" component={ WizardForm }/>
                            <Match pattern="/fieldArraysForm" component={ fieldArraysForm }/>
                            <Match pattern="/selectingFormValuesForm" component={ selectingFormValuesForm2 }/>
                            <Match pattern="/griddle" component={ Griddle1 }/>
                            <Miss component={ noMatch }/>
                          </div>
                        </div>
                      </BrowserRouter>
                    </Provider>

    ReactDOM.render(provider2, document.getElementById("content"));

``````



 

## ReactBoostrap 

Documentation of React Boostrap components : https://react-bootstrap.github.io/components.html
 
object ReactBootstrap contains native instances of boostrap components ( Well ,  Tooltip ,  Thumbnail ,  Tabs  ,  Table ,  Tab , ...). It must be imported in code. 

usage:
`````` 
import reactBootstrap.ReactBootstrap._
import reactBootstrap._
import react.xml.XmlToCreatElement
`````` 

###Example 
`````` 
@ScalaJSDefined
class Buttons(val props: JSPropsButtons[Any]) extends Component[JSPropsButtons[Any], Any](props) {
  override def componentWillMount: Unit = {}
  override def componentWillReceiveProps(nextProps: JSPropsButtons[Any], nextContext: js.Any) {}
  val onSelectAlert: js.Function = (eventKey: String) => {
    println(s"Alert from menu item.\neventKey: ${eventKey}");
  }
  val ListButtons = js.Array(("Default", 0), ("Primary", 1), ("Success", 2), ("Info", 3), ("Warning", 4), ("Danger", 5), ("Link", 6))

  @XmlToCreatElement(true)
  val renderDropdownButton: js.Function2[String, Int, Any] = (title: String, i: Int) => {
    <DropdownButton bsStyle={ title.toLowerCase() } title={ title } key={ i } id={ "dropdown-basic-" + i.toString() }>
      <MenuItem eventKey="1">Action</MenuItem>
      <MenuItem eventKey="2">Another action</MenuItem>
      <MenuItem eventKey="3" active={ true }>Active Item</MenuItem>
      <MenuItem divider={ true }/>
      <MenuItem eventKey="4">Separated link</MenuItem>
    </DropdownButton>

  }

  @XmlToCreatElement
  override def render(): Any = {
    <div>
      <h3>Buttons</h3>
      <ButtonGroup>
        <DropdownButton id="dropdwn1" bsStyle="success" title="Dropdown">
          <MenuItem key="1">Dropdown link</MenuItem>
          <MenuItem key="2">Dropdown link</MenuItem>
        </DropdownButton>
        <Button bsStyle="danger">Middle</Button>
        <Button bsStyle="warning">Right</Button>
      </ButtonGroup>
      <p></p>
      <div>
        <p>Fancy larger or smaller buttons? Add bsSize="large", bsSize="small", or bsSize="xsmall" for additional sizes.</p>
        <ButtonToolbar>
          <Button bsStyle="primary" bsSize="large">Large button</Button>
          <Button bsSize="large">Large button</Button>
        </ButtonToolbar>
        <ButtonToolbar>
          <Button bsStyle="primary">Default button</Button>
          <Button>Default button</Button>
        </ButtonToolbar>
        <ButtonToolbar>
          <Button bsStyle="primary" bsSize="small">Small button</Button>
          <Button bsSize="small">Small button</Button>
        </ButtonToolbar>
        <ButtonToolbar>
          <Button bsStyle="primary" bsSize="xsmall">Extra small button</Button>
          <Button bsSize="xsmall">Extra small button</Button>
        </ButtonToolbar>
      </div>
      <p> </p>
      <ButtonToolbar>
        <Button>Default</Button>
        <Button bsStyle="primary" disabled={ true }>Primary</Button>
        <Button bsStyle="success">Success</Button>
        <Button bsStyle="info">Info</Button>
        <Button bsStyle="warning">Warning</Button>
        <Button bsStyle="danger">Danger</Button>
        <Button bsStyle="link">Link</Button>
      </ButtonToolbar>
      <p></p>
      <ButtonToolbar>
        <Button bsStyle="primary" bsSize="large" active="active">Primary button </Button>
        <Button bsSize="large" active="active">button</Button>
      </ButtonToolbar>
      <p></p>
      <ButtonToolbar>
        <Button href="#">Link</Button>
        <Button>Button</Button>
      </ButtonToolbar>
      <p></p>
      <ButtonToolbar>
        <ButtonGroup>
          <Button>1</Button>
          <Button>2</Button>
          <Button>3</Button>
          <Button>4</Button>
        </ButtonGroup>
        <ButtonGroup>
          <Button>5</Button>
          <Button>6</Button>
          <Button>7</Button>
        </ButtonGroup>
        <ButtonGroup>
          <Button>8</Button>
        </ButtonGroup>
      </ButtonToolbar>
     
      <p></p>
      <ButtonGroup>
        <Button>1</Button>
        <Button>2</Button>
        <DropdownButton title="Dropdown" id="bg-nested-dropdown">
          <MenuItem eventKey="1">Dropdown link</MenuItem>
          <MenuItem eventKey="2">Dropdown link</MenuItem>
        </DropdownButton>
      </ButtonGroup>

     
      <p>Create a dropdown button with the DropdownButton  component </p>
      <ButtonToolbar>{ ListButtons.map(buttonAndId => renderDropdownButton(buttonAndId._1, buttonAndId._2)) }</ButtonToolbar>
      
    </div>

  }
`````` 

##Redux 
Object Redux constains utility functions (createStore, combineReducer, ...)

`````` 
import redux.Redux._
import redux._
import reactRedux._
`````` 


###Actions  
Redux Actions are implemented as Functions which return an object with a type and custom data : 
`````` 
@ScalaJSDefined
trait ActionAccountLoad extends js.Object with GenericAction {
   val accountData : AccountData
}
@ScalaJSDefined
object ActionsAccount extends js.Object  {
  
   val loadAccount: js.Function1[AccountData,ActionAccountLoad] = (data: AccountData) => {
    new ActionAccountLoad {
      val `type` = ACCOUNT_LOAD
      val accountData =  data
    }
  }
  ....
}
`````` 
###Reducers 
redux reducers functions take old state and data generated by actions  as parameters then return a new state 
`````` 
@ScalaJSDefined
object ReducerAccount extends js.Object {

  val accounts: js.Function2[UndefOr[AccountData], GenericAction, js.Any] = (stateBefore: UndefOr[AccountData], act: GenericAction) => {
    
    if (stateBefore.toOption == None) {
      new AccountData("georges", "lipkax", 58, "", false, "", "comment1")
    } else {
 

      act.`type`.toString match {
        case `ACCOUNT_LOAD` =>
          val action2 = act.asInstanceOf[ActionAccountLoad]
          action2.accountData

        case _ => {

          println("ReducerAccounnt case _ :" + act.`type`.toString)

          state
        }
      }
    }
  }
`````` 

###Creation of store combining reducers
``````
@ScalaJSDefined
class StateFriend(val stateFriend: State1) extends js.Object

@ScalaJSDefined
object Reducs extends js.Object {
  val form: js.Function = (stateBefore: js.Any, act: js.Any) => ReduxForm.reducer(stateBefore, act)
   val reduc2: js.Function = (stateBefore: js.UndefOr[StateFriend], act: GenericAction) => ReducerFriends.friends(stateBefore, act)
   val accountData: js.Function = (stateBefore: js.UndefOr[AccountData], act: GenericAction) => ReducerAccount.accounts(stateBefore, act)
}

@ScalaJSDefined
class State1(
  val friends: js.Array[Int],
  val friendsById: js.Array[Friend] // (id,(stared,literal())
  ) extends js.Object

 
object ConfigureStore {
  var store: Store[Nothing] = _
  val extension1 = js.Dynamic.global.window.__REDUX_DEVTOOLS_EXTENSION__
  val extension2 = js.Dynamic.global.window.__REDUX_DEVTOOLS_EXTENSION__()
  def getInstanceStore(): Store[_] = {
    val reducers = combineReducers(Reducs)
    store = createStore(reducers, extension2)
    return store
  }
}
``````

###Example of a connect Function with mapStateToProps and usage of Provider
``````  
    ....
     val store = ConfigureStore.getInstanceStore
    ....
    val mapStateToProps: js.Function = (state: js.Dictionary[Any]) => {
      val reduc2 = state.getOrElse("reduc2", null)
      js.Dynamic.literal("store" -> store, "friendList" -> reduc2)
    }
    val mapStateToProps2: js.Function = (state: js.Dynamic) => {
      js.Dynamic.literal("initialValues" -> state.accountData, "store" -> store)
    }

     
    val friendList = connect(mapStateToProps, null, null)(js.constructorOf[FriendListApp])
    @XmlToCreatElement(true)
    val provider = <Provider store={ store }>
    <Router history={ browserHistory }>
             <Route path="/" component={ App1 }>
             <IndexRoute component={ Home }/>  
             <Route path="/friends" component={ friendList }/>                             
              
    ...
``````


###Trigger redux actions  
we can either dispatch a selected action or  use  bindActionCreators (http://redux.js.org/docs/api/bindActionCreators.html)


``````
import examples.basicRouter.redux.newActions.Actions._
@js.native
trait JSPropsFriendListApp extends js.Object {
  def key: UndefOr[String] = js.native
  def ref: UndefOr[js.Function] = js.native
  def children: PropsChildren = js.native
  val store: Store[State1] = js.native
   def dispatch: js.Function1[Any,Any] = js.native
   val friendList:FriendObject=js.native

}

@ScalaJSDefined
class JSStateFriendListApp extends js.Object {
  var selectedKey = ""

}

@ScalaJSDefined
class FriendListApp(val props: JSPropsFriendListApp) extends Component[JSPropsFriendListApp, JSStateFriendListApp](props) {
  ... 
  val actions =  bindActionCreators(Actions, props.dispatch);
  
  
  @XmlToCreatElement(true)
  override def render(): Any = {
    <div>
        <h1>The FriendList</h1>
        <AddFriendInput_ addFriend={actions.addFriend} />
        <FriendList_ friends={this.props.friendList.stateFriend.friendsById} actions={actions} />
     </div>
    ....
       
  }
`````` 

we can then trigger a specific action
``````
 <Button bsStyle="info" onClick={ () => props.actions.starFriend(props.id) }>
``````



##ReduxForm  
``````
import com.glipka.easyReactJS.reduxForm._
import com.glipka.easyReactJS.reduxForm.ReduxForm._
``````
### Define Reducer 

``````
object Reducs extends js.Object {
  val form: js.Function = (stateBefore: js.Any, act: js.Any) => ReduxForm.reducer(stateBefore, act) 
....
``````
### Decorate component with reduxForm

``````
val fieldNormalizingForm = reduxForm(js.Dynamic.literal("form" -> "fieldNormalizingForm", "initialValues" -> js.Dynamic.literal("min" -> 1, "max" -> 10)))(js.constructorOf[FieldNormalizingForm])
... 
@XmlToCreatElement 
val provider = <Provider store={ store }>
                     <Router history={ browserHistory }>
                       <Route path="/fieldNormalizingForm" component={ fieldNormalizingForm }/>
... 
``````

### Available Props in package reduxForm 
####FieldProp
``````
@js.native
trait FieldProp extends js.Any {
 
  // true if any of the Fields have been marked as touched, false otherwise.
  val input: InputProps = js.native
  val meta: MetaProps = js.native
  val name: js.Dynamic = js.native
  val label: js.Dynamic = js.native
  val `type`: js.Dynamic = js.native

}
``````

####InputProps 
``````
@js.native
class InputProps extends js.Any {
  /**
   *     An alias for value only when value is a boolean.
   *      Provided for convenience of destructuring the whole field object into the props of a form element.
   *
   */
  var value: String = js.native
  var checked: Boolean = js.native
  /**
   * The name prop passed in.
   */

  var name: String = js.native

  /**
   * A function to call when the form field loses focus. It expects to either receive the React SyntheticEvent or the current value of the field.
   */
  val onBlur: js.Function1[js.Any, js.Any] = js.native
  

  /**
   *    A function to call when the form field is changed. It expects to either receive the React SyntheticEvent or the new value of the field.
   */
  def onChange: js.Function1[js.Any, js.Any ] = js.native

  /**
   *   A function to call when the form field receives a dragStart event.
   *   Saves the field value in the event for giving the field it is dropped into.
   */
  def onDragStart: js.Function1[js.Any, js.Any] = js.native

  /**
   *     A function to call when the form field receives a drop event.
   */
  def onDrop: js.Function1[js.Any, js.Any] = js.native

  /**
   *   A function to call when the form field receives focus.
   */
  def onFocus: js.Function  = js.native

}
``````

####MetraProps 
``````
@js.native
class MetaProps extends js.Any {

  /**
   *   true if this field currently has focus. It will only work if you are passing onFocus to your input element.
   */
  var active: Boolean = js.native

  /**
   * true if this field has been set with the AUTOFILL action and has not since been changed with a CHANGE action. This is useful to render the field in a way that the user can tell that the value was autofilled for them.
   */
  var autofilled: Boolean = js.native

  /**
   *    true if the form is currently running asynchronous validation because this field was blurred.
   */

  var asyncValidating: Boolean = js.native

  /**
   * true if the field value has changed from its initialized value. Opposite of pristine.
   */
  var dirty: Boolean = js.native

  /**
   *  The Redux dispatch function.
   */
  var dispatch: js.Function = js.native

  /**
   *   The error for this field if its value is not passing validation.
   *   Both synchronous, asynchronous, and submit validation errors will be reported here.
   */
  var error: js.Dynamic = js.native

 

  /**
   *  true if the field value fails validation (has a validation error). Opposite of valid.
   */
  var invalid: Boolean = js.native

  /**
   *  true if the field value is the same as its initialized value. Opposite of dirty.
   */
  var pristine: Boolean = js.native

  /**
   * true if the field is currently being submitted
   */
  var submitting: Boolean = js.native

  /**
   * true if the field has been touched. By default this will be set when the field is blurred.
   */
  var touched: Boolean = js.native

  /**
   *  true if the field value passes validation (has no validation errors). Opposite of invalid.
   */
  var valid: Boolean = js.native

  /**
   *  true if this field has ever had focus. It will only work if you are passing onFocus to your input element.
   */
  var visited: Boolean = js.native

}
``````

###Example of renderField 

`````` 
  @XmlToCreatElement(true)
  override def render(): JAny = {
    <form onSubmit={ props.handleSubmit }>
      <Field name="username" type="text" component={renderField } label="Username"/>
``````

``````
 @XmlToCreatElement(true)
  val renderField: js.Function = (props: FieldProp) =>
    <div>
      <label>{ props.label }</label>
      <div>
        <input type={ props.`type` } onFocus={ (evt: js.Any) => props.input.onFocus } onDrop={ (evt: js.Any) => props.input.onDrop(evt) } onDragStart={ (evt: js.Any) => props.input.onDragStart(evt) } onBlur={ (evt: js.Any) => props.input.onBlur(evt) } onChange={ (evt: js.Any) => props.input.onChange(evt) } name={ props.name } value={ props.input.value } placeholder={ props.input.name }/>
        <span> { props.meta.error }  </span>
      </div>
    </div>
 ``````


###Example of submitValidationForm   http://redux-form.com/6.0.0-alpha.5/examples/submitValidation/
``````
 @XmlToCreatElement(true)
  override def render(): JAny = {
    <form onSubmit={ props.handleSubmit(submit.bind(this)) }>
    ...
``````
``````
 val submit: js.Function = (values: js.Dynamic) => {
      ....
     val erreur1 = new SubmissionError(js.Dynamic.literal("username" -> "username does not exist", "_error" -> "Login failed!"))
     val rejectedPromise1=js.Promise.reject(erreur1)
     rejectedPromise1
     
``````

###Example of asyncValidate http://redux-form.com/6.0.0-alpha.5/examples/asyncValidation/
`````` 
  val asyncValidateForm = reduxForm(js.Dynamic.literal("form" -> "AsyncValidation", "validate" -> ValidateAsyncSubmit.validate, "asyncValidate" -> ValidateAsyncSubmit.asyncValidate, "asyncBlurFields" -> js.Array("username")))(js.constructorOf[AsyncValidateForm])
`````` 
`````` 
 @ScalaJSDefined
object ValidateAsyncSubmit extends js.Object {
  @ScalaJSDefined
  class Errors extends js.Object {
    var username = ""
    var password = ""

  }
 
 val asyncValidate: js.Function = (values: js.Dynamic) => {
    ...   
    throw new js.JavaScriptException(js.Dynamic.literal("username" -> "bad userName"))

  }
``````
###Selecting form values   http://redux-form.com/6.2.0/examples/selectingFormValues/

``````
 val selectingFormValuesForm1 = reduxForm(js.Dynamic.literal("form" -> "selectingFormValues"))(js.constructorOf[SelectingFormValuesForm])

    val selector = formValueSelector("selectingFormValues") // <-- same as form name
    val selectingFormValuesForm2 = connect(
      (state: js.Dictionary[Any]) => {
        // can select values individually
        val hasEmailValue = selector(state, "hasEmail")
        val favoriteColorValue = selector(state, "favoriteColor")
        // or together as a group
        val firstNameAndLastName = selector(state, "firstName", "lastName")
        val firstName = firstNameAndLastName.firstName
        val lastName = firstNameAndLastName.lastName
        js.Dynamic.literal(
          "hasEmailValue" -> hasEmailValue,
          "favoriteColorValue" -> favoriteColorValue,
          "fullName" -> (firstName + ":" + lastName))

      }, null, null)(selectingFormValuesForm1)
``````
``````
class SelectingFormValuesForm ...
 ...
 @XmlToCreatElement(true)
  override def render(): Any = { 
 ...
 {
        if (!isUndefined(props.favoriteColorValue) && props.favoriteColorValue.toString != "") {
          <div style={
            js.Dynamic.literal(
              "height" -> 80,
              "width" -> 200,
              "margin" -> "10px auto",
              "backgroundColor" -> props.favoriteColorValue)
          }/>
        }
      }
 ...
``````
###Wizard Form   http://redux-form.com/6.2.0/examples/wizard/
``````
 <Route path="/wizardForm" component={ WizardForm }/>
``````
``````
@ScalaJSDefined
class WizardForm ...
val WizardFormFirstPage1 = reduxForm(js.Dynamic.literal("form" -> "WizardFormFirstPage", "destroyOnUnmount" -> false, "validate" -> ValidateWizardForm.validate))(wizardFormFirstPage)
  val WizardFormSecondPage1 = reduxForm(js.Dynamic.literal("form" -> "WizardFormSecondPage", "destroyOnUnmount" -> false, "validate" -> ValidateWizardForm.validate))(wizardFormSecondPage)
  val WizardFormThirdPage1 = reduxForm(js.Dynamic.literal("form" -> "WizardFormThirdPage", "destroyOnUnmount" -> false, "validate" -> ValidateWizardForm.validate))(wizardFormThirdPage)
... 
val previousPage: js.Function = () => {
    val currentState = this.state
    this.setState(new JSStateWizardForm(currentState.page - 1))
  }
...
@XmlToCreatElement(true)
  override def render(): JAny = {
    <div>
      { val pageNumber = state.page }
      { if (state.page == 1) <WizardFormFirstPage1 onSubmit={ nextPage.bind(this) }/> }
      { if (state.page == 2) <WizardFormSecondPage1 previousPage={ previousPage.bind(this) } onSubmit={ nextPage.bind(this) }/> }
...
``````

###Example FieldArrayForm http://redux-form.com/6.2.0/examples/fieldArrays/

``````
@ScalaJSDefined
class FieldArraysForm ...
...
 @XmlToCreatElement(true)
  override def render(): JAny = {
    <form onSubmit={ props.handleSubmit }>
      <Field name="clubName" type="text" component={ renderField } label="Club Name"/>
      <FieldArray name="members" component={ renderMembers }/>
      <div>
        <button type="submit" disabled={ props.submitting }>Submit</button>
        <button type="button" disabled={ props.pristine || props.submitting } onClick={ props.reset }>Clear Values</button>
      </div>
    </form>

 @XmlToCreatElement(true)
  val renderMembers: js.Function = (props1: FieldArrayProp) =>
    <ul>
      <li>
        <button type="button" onClick={ () => props1.fields.push(literal()) }>Add Member</button>
        { <span>{ props.error }</span> }
      </li>
      {
        props1.fields.map(
          (member: String, index: Int) =>
            <li key={ index }>
              <button type="button" title="Remove Member" onClick={ () => props1.fields.remove(index) }>Remove Member</button>
              <h4>Member   #{ index + 1 }</h4>
              <Field name={ member + ".firstName" } type="text" component={ renderField } label="First Name"/>
              <Field name={ member + ".lastName" } type="text" component={ renderField } label="Last Name"/>
              <FieldArray name={ member + ".hobbies" } component={ renderHobbies }/>
            </li>)
      }
    </ul>
...

``````
