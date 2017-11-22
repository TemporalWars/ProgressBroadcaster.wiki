<div class="wikidoc">
<p>To use the <strong>Progress-Broadcaster</strong> components, simply follow the instructions below;<br>
<br>
<strong>#1.</strong> For the project/assembly which you want to broadcast progress information for, include reference to the following assemblies:
<br>
<br>
</p>
<pre>ImageNexus.BenScharbach.Common.ProgressBar.Simple.Broadcaster.Interfaces;
ImageNexus.BenScharbach.Common.ProgressBar.Simple.Broadcaster;
</pre>
<p><br>
<br>
<strong>#2.</strong> Create an instance of the <em>IProgressBroadcasting</em> component in the project/assembly to broadcast;<br>
<br>
</p>
<pre>private readonly IProgressBroadcasting _progressBroadcasting = new ProgressBroadcasting(); 
</pre>
<p><br>
<br>
<strong>#3.</strong> Create a Property to expose the new <em>IProgressBroadcasting</em> component;<br>
<br>
</p>
<pre>public IProgressBroadcasting ProgressBroadcasting
{
     get { return _progressBroadcasting; }
}
</pre>
<p><br>
<br>
<strong>#4.</strong> To send some progress iteration message, use the following method call;<br>
<br>
</p>
<pre>_progressBroadcasting.BroadcastProgressMessage(this, {&quot;[count], [total-count], ref [header-name]&quot;});
Thread.Sleep(1); // (3.3.17): Thread.Sleep call is important to allow the message to move towards the receiving assembly.
</pre>
<p>&nbsp;</p>
</div><div class="ClearBoth"></div>