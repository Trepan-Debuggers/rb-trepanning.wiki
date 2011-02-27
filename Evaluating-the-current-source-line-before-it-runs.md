I find I sometimes want to run the line that's about to be executed to see if I want to step into methods that are called.

For example:

```ruby
xx (/usr/local/lib/ruby/1.9.1/irb.rb:99 @13)
@context = Context.new(self, workspace, input_method, output_method)
(trepan): 
```

I had been cutting and pasting the command as shown, but realized I could do better if I made a command for this. So that's what I've done.

If you run the _eval_ command without any arguments, it will run the command that is about to be run. 

```ruby
(trepan): eval
eval: @context = Context.new(self, workspace, input_method, output_method)
conf.ap_name="irb"
conf.auto_indent_mode=false
...
conf.verbose=nil
conf.workspace=#<IRB::WorkSpace:0xb9bfacc @binding=#<Binding:0xb9befc8>, @main=main>
(trepan): 
```

This was working fine, until I started coming across tests inside _if_, _elsif_, and _until_ blocks. For example: 

```ruby
if @CONF[:SCRIPT]
(trepan): list
 50    	  def IRB.start(ap_path = nil)
 51    	    $0 = File::basename(ap_path, ".rb") if ap_path
 52    	
 53    	    IRB.setup(ap_path)
 54    	
 55  ->	    if @CONF[:SCRIPT]
 56    	      irb = Irb.new(nil, @CONF[:SCRIPT])
 57    	    else
 58    	      irb = Irb.new
 59    	    end
(trepan): 
```

Suppose I want to know which branch I'm going to take before taking the branch. That way I might even be able to change which way to go by changing the test before it runs in the debugged program. (In the above example, I could set _@CONF[:SCRIPT]_. 

So for this, if you alias eval with a name that ends in ? it will strip off any leading _if_, _until_, _while_, _elsif_, or _return_.

```ruby
(trepan): ev?
eval: @CONF[:SCRIPT]

(trepan):
```

Above, the blank line indicates that the values was in fact _nil_. 
