<html><head></head><body><h1>Where Tentacli Looks for Configs</h1><p>This page explains <strong>where you should put your config files</strong> and <strong>in what order Tentacli will try to find them</strong>. The goal is simple: you always know which file is being used, and you don’t accidentally commit secrets.</p><p>There are <strong>4 lookup points</strong>, ordered by <strong>authority</strong>. The first one that contains the file wins.</p><hr><h2>Lookup Order (Highest Authority First)</h2><h3>1. Explicit Override — <code>TENTACLI_CONFIG_DIR</code></h3><p>If this environment variable is set, Tentacli treats it as the <strong>root config folder</strong>.</p><p><strong>Use this for:</strong></p><ul><li><p>Servers</p></li><li><p>CI</p></li><li><p>Containers</p></li><li><p>Any setup where configs must live outside the repo</p></li></ul><p><strong>Layout:</strong></p><pre><code class="language-text">$TENTACLI_CONFIG_DIR/
  network.toml
  plugins.toml
</code></pre><p><strong>Example:</strong></p><pre><code class="language-bash">export TENTACLI_CONFIG_DIR=/etc/tentacli
</code></pre><p>This is the <strong>safest option</strong> for secrets: nothing in this folder belongs in Git.</p><hr><h3>2. OS User Config Directory (Cross-Platform Default)</h3><p>If no override is set, Tentacli falls back to the <strong>standard per-user config directory of your OS</strong>. The folder is namespaced by the application name, so it doesn’t clash with anything else.</p><p><strong>Paths by platform:</strong></p>

<table>
  <thead>
    <tr>
      <th>Platform</th>
      <th>Path</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Linux / BSD</td>
      <td><code>~/.config/tentacli/</code></td>
    </tr>
    <tr>
      <td>Windows</td>
      <td><code>%APPDATA%\tentacli\</code></td>
    </tr>
    <tr>
      <td>macOS</td>
      <td><code>~/Library/Application Support/tentacli/</code></td>
    </tr>
  </tbody>
</table>

</pre><p><strong>Use this for:</strong></p><ul><li><p>Local user setups</p></li><li><p>Personal API keys / passwords</p></li><li><p>Anything you don’t want in the repository</p></li></ul><hr><h3>3. Current Working Directory</h3><p>If the file wasn’t found above, Tentacli checks the <strong>folder you started the program from</strong>.</p><p><strong>Use this for:</strong></p><ul><li><p>Testing</p></li><li><p>Multiple config sets in different project folders</p></li></ul><p><strong>Warning:</strong> This is easy to accidentally commit. Add these files to <code>.gitignore</code> if you use this mode.</p><hr><h3>4. Development Fallback (Repository Only)</h3><p>When running with <code>cargo run</code>, Tentacli also checks inside the <code class="language-text">src/plugins</code> directory.</p><p><strong>Use this for:</strong></p><ul><li><p>Example configs</p></li><li><p>Defaults for contributors</p></li><li><p>Plugin development</p></li></ul><p>These files are assumed to be <strong>safe to commit</strong> (no secrets).</p><p>Tentacli always stops at the <strong>first file it finds</strong>.</p><hr><h2>Quick Check</h2><p>If something behaves strangely, ask yourself:</p><blockquote><p>“Which of the four locations contains this file?”</p></blockquote><p>That one is the one Tentacli is using.</p><hr><h2>Summary</h2><p>Tentacli searches for configs in this order:</p><pre><code class="language-text">1. $TENTACLI_CONFIG_DIR/&lt;file&gt;
2. OS user config dir / tentacli / &lt;file&gt;
3. ./&lt;file&gt;
4. src/plugins/&lt;file&gt;   (cargo run only)
</code></pre><p>Put secrets high, examples low. Keep control over which layer wins.</p></body></html>