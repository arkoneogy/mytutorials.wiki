<div class="article js-hide-during-search">
<h2>Fork A Repo</h2>
  <div class="article-body content-body wikistyle markdown-format">
    <div class='intro'></div>

    

<div class="intro">

<p>A <em>fork</em> is a copy of a repository. Forking a repository allows you to freely experiment with changes without affecting the original project.</p>

</div>

<p>Most commonly, forks are used to either propose changes to someone else's project or to use someone else's project as a starting point for your own idea.</p>

<h5>Propose changes to someone else's project</h5>

<p>A great example of using forks to propose changes is for bug fixes. Rather than logging an issue for a bug you've found, you can:</p>

<ul>
<li>Fork the repository.</li>
<li>Make the fix.</li>
<li>Submit a <em>pull request</em> to the project owner.</li>
</ul>

<p>If the project owner likes your work, they might pull your fix into the original repository!</p>

<h5>Use someone else's project as a starting point for your own idea.</h5>

<p>At <a href="http://opensource.org/about">the heart of open source</a> is the idea that by sharing code, we can make better, more reliable software.</p>

<p>In fact, when you create a repository on GitHub, you have a choice of automatically including a <a href="http://choosealicense.com/">license file</a>, which determines how you want your project to be shared with others.</p>

<h3>
Fork an example repository</h3>

<p>Forking a repository is a simple two-step process. We've created a repository for you to practice with!</p>

<ol>
<li>On GitHub, navigate to the <a href="https://github.com/arkoneogy/mytutorials">arkoneogy/mytutorials</a> repository.</li>
<li>In the top-right corner of the page, click <strong>Fork</strong>.
</li>
</ol>

<p>That's it! Now, you have a <em>fork</em> of the original arkoneogy/mytutorials repository.</p>

<h3>
<a name="keep-your-fork-synced" class="anchor" href="#keep-your-fork-synced"><span class="octicon octicon-link"></span></a>Keep your fork synced</h3>

<p>You might fork a project in order to propose changes to the <em>upstream</em>, or original, repository. In this case, it's good practice to regularly sync your fork with the upstream repository. To do this, you'll need to use Git on the command line. You can practice setting the upstream repository using the same <a href="https://github.com/arkoneogy/mytutorials">arkoneogy/mytutorials</a> repository you just forked!</p>

<h4>
Step 1: Set Up Git</h4>

<p>If you haven't yet, you should first set up Git. Don't forget to set up authentication to GitHub from Git as well.</p>

<h4>
<a name="step-2-create-a-local-clone-of-your-fork" class="anchor" href="#step-2-create-a-local-clone-of-your-fork"><span class="octicon octicon-link"></span></a>Step 2: Create a local clone of your fork</h4>

<p>Right now, you have a fork of the arkoneogy/mytutorials repository, but you don't have the files in that repository on your computer. Let's create a <em>clone</em> of your fork locally on your computer.</p>

<ol>
<li>On GitHub, navigate to <strong>your fork</strong> of the mytutorials repository.</li>
<li>In the right sidebar of your fork's repository page, click <span class="octicon octicon-clippy" aria-label="The clipboard icon " title="The clipboard icon "></span> to copy the clone URL for your fork.
</li>
<li><p>Open Terminal (for Mac and Linux users) or the command prompt (for Windows users).</p></li>
<li>
<p>Type <code>git clone</code>, and then paste the URL you copied in Step 2. It will look like this, with your GitHub username instead of <code>YOUR-USERNAME</code>:</p>

<pre class="command-line">
<span class="command">git clone https://github.com/<em>YOUR-USERNAME</em>/mytutorials</span>
</pre>
</li>
<li>
<p>Press <strong>Enter</strong>. Your local clone will be created.</p>

<pre class="command-line">
<span class="command">git clone https://github.com/<em>YOUR-USERNAME</em>/mytutorials</span>
<span class="output"><span># </span>Cloning into `mytutorials`...</span>
<span class="output"><span># </span>remote: Counting objects: 10, done.</span>
<span class="output"><span># </span>remote: Compressing objects: 100% (8/8), done.</span>
<span class="output"><span># </span>remove: Total 10 (delta 1), reused 10 (delta 1)</span>
<span class="output"><span># </span>Unpacking objects: 100% (10/10), done.</span>
</pre>
</li>
</ol>

<p>Now, you have a local copy of your fork of the arkoneogy/mytutorials repository!</p>

<h4>
Step 3: Configure Git to sync your fork with the original arkoneogy/mytutorials repository</h4>

<p>When you fork a project in order to propose changes to the original repository, you can configure Git to pull changes from the original, or <em>upstream</em>, repository into the local clone of your fork.</p>

<ol>
<li>On GitHub, navigate to the <a href="https://github.com/arkoneogy/mytutorials">arkoneogy/mytutorials</a> repository.</li>
<li>In the right sidebar of the repository page, click <span class="octicon octicon-clippy" aria-label="The clipboard icon " title="The clipboard icon "></span> to copy the clone URL for the repository.
</li>
<li><ol>
<li>Open Terminal (for Mac and Linux users) or the command prompt (for Windows users).</li>
</ol></li>
<li>
<p>Change directories to the location of the fork you cloned in Step 2: Create a local clone of your fork.</p>

<ul>
<li>To go to your home directory, type just <code>cd</code> with no other text.</li>
<li>To list the files and folders in your current directory, type <code>ls</code>.</li>
<li>To go into one of your listed directories, type <code>cd your_listed_directory</code>.</li>
<li>To go up one directory, type <code>cd ..</code>.</li>
</ul>
</li>
<li>
<p>Type <code>git remote -v</code> and press <strong>Enter</strong>. You'll see the current configured remote repository for your fork.</p>

<pre class="command-line">
<span class="command">git remote -v</span>
<span class="output"><span># </span>origin  https://github.com/<em>YOUR_USERNAME</em>/<em>YOUR_FORK</em>.git (fetch)</span>
<span class="output"><span># </span>origin  https://github.com/<em>YOUR_USERNAME</em>/<em>YOUR_FORK</em>.git (push)</span>
</pre>
</li>
<li>
<p>Type <code>git remote add upstream</code>, and then paste the URL you copied in Step 2 and press <strong>Enter</strong>. It will look like this:</p>

<pre class="command-line">
<span class="command">git remote add upstream https://github.com/arkoneogy/mytutorials.git</span>
</pre>
</li>
<li>
<p>To verify the new upstream repository you've specified for your fork, type <code>git remote -v</code> again. You should see the URL for your fork as <code>origin</code>, and the URL for the original repository as <code>upstream</code>.</p>

<pre class="command-line">
<span class="command">git remote -v</span>
<span class="output"><span># </span>origin    https://github.com/<em>YOUR_USERNAME</em>/<em>YOUR_FORK</em>.git (fetch)</span>
<span class="output"><span># </span>origin    https://github.com/<em>YOUR_USERNAME</em>/<em>YOUR_FORK</em>.git (push)</span>
<span class="output"><span># </span>upstream  https://github.com/<em>ORIGINAL_OWNER</em>/<em>ORIGINAL_REPOSITORY</em>.git (fetch)</span>
<span class="output"><span># </span>upstream  https://github.com/<em>ORIGINAL_OWNER</em>/<em>ORIGINAL_REPOSITORY</em>.git (push)</span>
</pre>
</li>
</ol>

<p>Now, you can keep your fork synced with the upstream repository with a few Git commands.</p>
