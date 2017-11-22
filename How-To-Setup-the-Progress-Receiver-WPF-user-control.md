<div class="wikidoc">
<p>To use the <strong>Progress-Receiver</strong> components, simply follow the instructions below;<br>
<br>
<strong>#1.</strong> For the project/assembly which you want to receive broadcast messages, include reference to the following assembly at the top of the XAML page:
<br>
<br>
</p>
<pre>xmlns:progressReceiver=&quot;clr-namespace:ImageNexus.BenScharbach.Common.ProgressBar.Simple.Receiver;assembly=ImageNexus.BenScharbach.Common.ProgressBar.Simple.Receiver&quot;;
</pre>
<p><br>
<br>
<strong>#2.</strong> Drop a copy of the ProgressBarReceiver XAML control into your window;<br>
<br>
</p>
<pre>&lt;progressReceiver:ProgressBarReceiver Grid.Row=&quot;0&quot; Height=&quot;10&quot; HorizontalAlignment=&quot;Left&quot; Margin=&quot;0&quot; Name=&quot;ProgressBarItem&quot; VerticalAlignment=&quot;Top&quot; Width=&quot;{Binding ElementName=dgSearchResults, Path=ActualWidth}&quot; /&gt;
</pre>
<p><br>
<br>
<strong>#3.</strong> Now connect to the ProgressBroadcasting component in your other projects by calling the ConnectToProgressBroadcaster(<a href="/wikipage?title=IProgressBroadcasting&referringTitle=How-To%20Setup%20the%20Progress-Receiver%20WPF%20user-control%3f">IProgressBroadcasting</a>)
 method and passing in your interface for IProgressBroadcasting;<br>
<br>
</p>
<pre>public IProgressBroadcasting ProgressBroadcasting
{
// Connect to the ProgressBroadcaster's connection port.                         ProgressBarItem.ConnectToProgressBroadcaster(otherAssembly.ProgressBroadcasting);
}
</pre>
<p><br>
<br>
<strong>#4.</strong> Call Reset() method to restart a new progress-receiver iteration;<br>
<br>
</p>
<pre>// Reset progress-animation for resuse.
ProgressBarItem.Reset();
</pre>
<p><br>
<br>
<strong>#5.</strong> The iteration work or call to the broadcasting assembly MUST be run inside some Threading operation; otherwise, the UI will be blocked.</p>
<pre>// Run progress intense operation in Task thread;
Task.Factory.StartNew(ProgressAction);

private void ProgressAction()
{
// Call Reset()
ProgressBarItem.Reset();

// Run long running progress-bar intense operation which uses the ProgressBroadcaster
otherAssembly.SomeLongRunningOp();

// Any UI calls from inside this Task context must be sent via the Dispatcher call.
}

</pre>
<p><br>
<br>
<strong>#6.</strong> To catch the messages sent from the broadcasting assembly, use the following code to subscribe to the ProgressIteration event.</p>
<pre>// Subscribe to IProgressBroadcaster.ProgressIteration event.
otherAssembly.ProgressBroadcasting.ProgressIteration &#43;= ProgressBroadcasting_ProgressIteration;

// Example code for event-handler;
private void ProgressBroadcasting_ProgressIteration(object sender, ProgressEventArgs e)
{
    var message = e.Header;
    TextBlockControl.Text = message;    
}
</pre>
</div><div class="ClearBoth"></div>