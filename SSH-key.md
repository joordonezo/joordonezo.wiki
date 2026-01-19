<html>
<body>
<!--StartFragment--><h2>⚠️ IMPORTANTE</h2>
<ul>
<li>La clave se crea <strong>en tu máquina local</strong> (NO en el servidor)</li>
<li><strong>Sin passphrase</strong></li>
<li>Tipo <strong>ed25519</strong></li>
</ul>
<hr>
<h2>1️⃣ Generar la clave (LOCAL)</h2>
<p>En tu máquina (PC / laptop):</p>
<pre><code class="language-bash">ssh-keygen -t ed25519 -C&quot;github-actions&quot;

</code></pre>
<p>Cuando pregunte:</p>
<pre><code>Enter file in which to save the key:

</code></pre>
<p>Escribe:</p>
<pre><code>/home/TU_USUARIO/.ssh/github_actions

</code></pre>
<p>(o simplemente pega esto si estás en Linux/macOS)</p>
<p>👉 <strong>NO pongas passphrase</strong>, solo Enter.</p>
<p>Esto crea:</p>
<pre><code>~/.ssh/github_actions      ← PRIVATE KEY (para GitHub)
~/.ssh/github_actions.pub  ← PUBLIC KEY (para el servidor)

</code></pre>
<hr>
<h2>2️⃣ Copiar la clave pública al servidor (usuario github)</h2>
<pre><code class="language-bash">ssh-copy-id -i ~/.ssh/github_actions.pub github@IP_DEL_SERVIDOR

</code></pre>
<p>Si <code>ssh-copy-id</code> no existe:</p>
<pre><code class="language-bash">cat ~/.ssh/github_actions.pub | ssh github@IP_DEL_SERVIDOR&quot;mkdir -p ~/.ssh &amp;&amp; chmod 700 ~/.ssh &amp;&amp; cat &gt;&gt; ~/.ssh/authorized_keys &amp;&amp; chmod 600 ~/.ssh/authorized_keys&quot;

</code></pre>
<hr>
<h2>3️⃣ Probar la conexión (OBLIGATORIO)</h2>
<pre><code class="language-bash">ssh -i ~/.ssh/github_actions github@IP_DEL_SERVIDOR

</code></pre>
<p>Debe entrar <strong>sin pedir password</strong>.</p>
<p>Si falla → no sigas, dime el error.</p>
<hr>
<h2>4️⃣ Configurar GitHub Secrets</h2>
<h3>🔹 SSH_USER</h3>
<pre><code>github

</code></pre>
<h3>🔹 SSH_PRIVATE_KEY</h3>
<p>Copia <strong>TODO</strong> el contenido de:</p>
<pre><code class="language-bash">cat ~/.ssh/github_actions

</code></pre>
<p>Incluyendo:</p>
<pre><code>-----BEGIN OPENSSHPRIVATEKEY-----
...
-----END OPENSSHPRIVATEKEY-----

</code></pre>
<p>Pégalo como <strong>un solo secret</strong>.</p>
<hr>
<h2>5️⃣ Verificación final</h2>
<p>Cuando hagas <code>git push main</code>, en los logs del workflow debes ver:</p>
<pre><code>ssh: Connectedto github@IP_DEL_SERVIDOR

</code></pre>
<hr>
<h1>🧠 Resumen rápido</h1>

Elemento | Valor
-- | --
Usuario servidor | github
SSH key name | github_actions
SSH_USER | github
SSH_PRIVATE_KEY | clave privada completa


<!-- notionvc: e55cad64-66c6-469d-921c-ba7294b46395 --><!--EndFragment-->
</body>
</html>