## Install

Mirah is under active development so I recommend installing from the [[git repository|https://github.com/mirah/mirah]] as explained in the [[read me|https://github.com/mirah/mirah/blob/master/README.txt]].  The bash commands from the readme are reproduced below (and fall under under Mirah's [[Apache 2.0 license|https://github.com/mirah/mirah/blob/master/LICENSE]]).

```bash
# Copy and paste into a bash shell.
git clone http://github.com/mirah/mirah.git ;\
cd mirah ;\
bundle install ;\
rake gem ;\
gem install pkg/mirah-*.gem
```

To install the GWT SDK from Eclipse, see the [[Google documentation|http://code.google.com/webtoolkit/gettingstarted.html]].  To follow along, you only need ```gwt-user.jar``` from the [[GWT SDK 2.3.0|http://google-web-toolkit.googlecode.com/files/gwt-2.3.0.zip]].  Note that I've renamed gwt-user to gwt-user-2.3.0.jar for clarity.

All the code examples that follow are released under the [[Apache 2.0 license|http://www.apache.org/licenses/LICENSE-2.0.txt]].

## Poke Button - Example 1
```java
// Run.java
import com.google.gwt.core.client.EntryPoint;
import com.google.gwt.user.client.ui.Button;
import com.google.gwt.user.client.ui.RootPanel;

public class Run implements EntryPoint {

  public void onModuleLoad() {
    final Button pokeButton = new Button("Poke");

    RootPanel.get().add(pokeButton);      
  }
}
```

```ruby
# run.mirah
import com.google.gwt.core.client.EntryPoint
import com.google.gwt.user.client.ui.Button
import com.google.gwt.user.client.ui.RootPanel

class Run; implements EntryPoint

  def onModuleLoad; returns void
    pokeButton = Button.new 'Poke'

    RootPanel.get.add pokeButton
  end
end
```

Compile the mirah example to Java source with the following command:

```bash
mirahc -c gwt-user-2.3.0.jar -j run.mirah
```

Compiling will yield the following generated output.

```java
// Generated from run.mirah
public class Run extends java.lang.Object implements com.google.gwt.core.client.EntryPoint {
  public void onModuleLoad() {
    com.google.gwt.user.client.ui.Button pokeButton = null;
    pokeButton = new com.google.gwt.user.client.ui.Button("Poke");
    com.google.gwt.user.client.ui.RootPanel temp$1 = com.google.gwt.user.client.ui.RootPanel.get();
    temp$1.add(pokeButton);
  }
}
```

## Adding a Click Handler - Example 2

Let's spice things up with a click handler that creates a JavaScript alert.

```java
// Run.java
import com.google.gwt.core.client.EntryPoint;
import com.google.gwt.event.dom.client.ClickEvent;
import com.google.gwt.event.dom.client.ClickHandler;
import com.google.gwt.user.client.Window;
import com.google.gwt.user.client.ui.Button;
import com.google.gwt.user.client.ui.RootPanel;

public class Run implements EntryPoint {

  public void onModuleLoad() {
    final Button pokeButton = new Button("Poke");
    
    pokeButton.addClickHandler(new ClickHandler() {
      public void onClick(ClickEvent event) {
        Window.alert("!");
      }
    });    
    
    RootPanel.get().add(pokeButton);      
  }
}
```

```ruby
# run.mirah
import com.google.gwt.core.client.EntryPoint
import com.google.gwt.event.dom.client.ClickEvent
import com.google.gwt.event.dom.client.ClickHandler
import com.google.gwt.user.client.Window
import com.google.gwt.user.client.ui.Button
import com.google.gwt.user.client.ui.RootPanel

class MyClickHandler; implements ClickHandler

  def onClick(event:ClickEvent); returns void
      Window.alert '!'
  end
end

class Run; implements EntryPoint

  def onModuleLoad; returns void
    pokeButton = Button.new 'Poke'
    pokeButton.addClickHandler MyClickHandler.new

    RootPanel.get.add pokeButton
  end
end
```

Notice that each class has a seperate file when compiled to Java.

```java
// Generated from run.mirah
public class MyClickHandler extends java.lang.Object implements com.google.gwt.event.dom.client.ClickHandler {
  public void onClick(com.google.gwt.event.dom.client.ClickEvent event) {
    com.google.gwt.user.client.Window.alert("!");
  }
}
```
```java
// Generated from run.mirah
public class Run extends java.lang.Object implements com.google.gwt.core.client.EntryPoint {
  public void onModuleLoad() {
    com.google.gwt.user.client.ui.Button pokeButton = null;
    pokeButton = new com.google.gwt.user.client.ui.Button("Poke");
    pokeButton.addClickHandler(new MyClickHandler());
    com.google.gwt.user.client.ui.RootPanel temp$1 = com.google.gwt.user.client.ui.RootPanel.get();
    temp$1.add(pokeButton);
  }
}
```

## Using JSNI - Example 3

Now let's use JSNI (JavaScript Native Invocation) to trigger the alert box.  JSNI allows us to use regular JavaScript inside a GWT project.

```java
// Run.java
import com.google.gwt.core.client.EntryPoint;
import com.google.gwt.event.dom.client.ClickEvent;
import com.google.gwt.event.dom.client.ClickHandler;
import com.google.gwt.user.client.ui.Button;
import com.google.gwt.user.client.ui.RootPanel;

public class Run implements EntryPoint {
  
    public final native void bang() /*-{
       alert("!");
     }-*/;

  public void onModuleLoad() {
    final Button pokeButton = new Button("Poke");
    
    pokeButton.addClickHandler(new ClickHandler() {
      public void onClick(ClickEvent event) {
        bang();
      }
    });    
    
    RootPanel.get().add(pokeButton);      
  }
}
```

Mirah also has JSNI support!  The quotes around S avoid interpolation of the heredoc and the - enables S to be indented.

```ruby
# run.mirah
import com.google.gwt.core.client.EntryPoint
import com.google.gwt.event.dom.client.ClickEvent
import com.google.gwt.event.dom.client.ClickHandler
import com.google.gwt.user.client.Window
import com.google.gwt.user.client.ui.Button
import com.google.gwt.user.client.ui.RootPanel

class MyClickHandler; implements ClickHandler
  # return type, method name, JavaScript
  def_jsni void, bang, <<-'S'
    alert("!");
  S

  def onClick(event:ClickEvent); returns void
      bang
  end
end

class Run; implements EntryPoint

  def onModuleLoad; returns void
    pokeButton = Button.new 'Poke'
    pokeButton.addClickHandler MyClickHandler.new

    RootPanel.get.add pokeButton
  end
end
```

```java
// Generated from run.mirah
public class MyClickHandler extends java.lang.Object implements com.google.gwt.event.dom.client.ClickHandler {
  public native void bang() /*-{
      alert("!");
  }-*/;
  public void onClick(com.google.gwt.event.dom.client.ClickEvent event) {
    this.bang();
  }
}
```

```java
// Generated from run.mirah
public class Run extends java.lang.Object implements com.google.gwt.core.client.EntryPoint {
  public void onModuleLoad() {
    com.google.gwt.user.client.ui.Button pokeButton = null;
    pokeButton = new com.google.gwt.user.client.ui.Button("Poke");
    pokeButton.addClickHandler(new MyClickHandler());
    com.google.gwt.user.client.ui.RootPanel temp$1 = com.google.gwt.user.client.ui.RootPanel.get();
    temp$1.add(pokeButton);
  }
}
```