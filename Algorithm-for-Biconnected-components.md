<p>While working on algorithm to trace <a href="https://en.wikipedia.org/wiki/Biconnected_component">Biconnected components</a> for <a href="https://github.com/nesterovsky-bros/xslt-graph">Graph API in the XSLT</a>&nbsp; we realized that we implemented it unconventionally.</p>
<h3>A pseudocode in <a href="https://en.wikipedia.org/wiki/Biconnected_component">Wikipedia</a> is:</h3>

<pre>GetArticulationPoints(i, d)
    visited[i] := true
    depth[i] := d
    low[i] := d
    childCount := 0
    isArticulation := false

    <b>for each</b> ni <b>in</b> adj[i] <b>do</b>
        <b>if</b> not visited[ni] <b>then</b>
            parent[ni] := i
            GetArticulationPoints(ni, d + 1)
            childCount := childCount + 1
            <b>if</b> low[ni] ≥ depth[i] <b>then</b>
                isArticulation := true
            low[i] := Min (low[i], low[ni])
        <b>else if</b> ni ≠ parent[i] <b>then</b>
            low[i] := Min (low[i], depth[ni])
    <b>if</b> (parent[i] ≠ <b>null</b> <b>and</b> isArticulation) <b>or</b> (parent[i] = <b>null</b> <b>and</b> childCount &gt; 1) <b>then</b>
        Output i as articulation point</pre>

  <p>That algorithm is based on the fact that connected graph can be represented as a tree of biconnected components. Vertices of such <b>tree</b> are called articulation points. Implementation deals with a depth of each vertex, and with a lowpoint parameter that is also related to vertex depth during Depth-First-Search.</p>

<p>Out of interest we approached to the problem from different perspective. A vertex is an articulation point if it has neighbors that cannot be combined into a path not containing this vertex. As well as classical algorithm we use Depth-First-Search to navigate the graph, but in contrast we collect cycles that pass through each vertex. If during back pass of Depth-First-Search we find not cycle from &quot;child&quot; to &quot;ancestor&quot; then it is necessary an articulation point.</p>

<h3>Here is pseudocode:</h3>

<pre>GetArticulationPoints(v, p) -&gt; result
    index = index + 1
    visited[v] = index 
    result = index
    articulation = p = null ? -1 : 0

    <b>for each</b> n <b>in</b> neighbors of v <b>except</b> p <b>do</b>
        <b>if</b> visited[n] = 0 <b>then</b>
            nresult = GetArticulationPoints(n, v)
            result = min(result, nresult)

            <b>if</b> nresult &gt;= visited[v] <b>then</b>
                articulation = articulation + 1
        <b>else</b>
            result = min(result, visited[n])

    <b>if</b> articulation &gt; 0 <b>then</b>
        Output v as articulation point</pre>

<p>Algorithms&#39; complexity are the same.</p>
<p>What is interesting is that we see no obvious way to transform one algorithm into the other except from starting from Graph theory.</p>

<p><b>Note:</b> After series of refactorings (see history of this page) we came to a form that is yet different but very similar to classical.</p>

<h3>Non-recursive pseudocode:</h3>

<pre>GetArticulationPoints(v, p)
state = 0

<b>repeat</b>
  <b>when</b> state = 0:
      index = index + 1
      visited[v] = index 
      result = index
      articulation = p = null ? -1 : 0
      iterator = neighbors <b>of</b> v <b>except</b> p
      state = 1
      <b>next</b>

  <b>when</b> state = 1:
      <b>if</b> (has more in iterator) <b>then</b>
          n = next from iterator

          <b>if</b> visited[n] != 0 <b>then</b>
              result = min(result, visited[n])

              <b>next</b>
          <b>else</b>
              push(v, p, result, articulation, iterator)
              p = v
              v = n
              state = 0
              <b>next</b>
      <b>else</b>
          <b>if</b> articulation > 0 <b>then</b>
              Output v as articulation point

          nresult = result

          <b>if</b> pop(v, p, result, articulation, iterator) <b>then</b>
              result = min(result, nresult)

            <b>  if</b> nresult &gt;= visited[v] <b>then</b>
                  articulation = articulation + 1

              <b>next</b>
          <b>else</b>
              <b>break</b></pre>

<h3>Pseudocode for biconnected components:</h3>

<pre>GetBiconnectedComponents(v, p) -> result
  index = index + 1
  visited[v] = index 
  result = index
  components[index] = v

  <b>for each</b> n in neighbors of v <b>except</b> p <b>do</b>
      <b>if</b> visited[n] = 0 <b>then</b>
          nresult = GetBiconnectedComponents(n, v)

          <b>if</b> nresult >= visited[v] <b>then</b>
              Output components[nresult] as biconnected component
              components[visited[v]] = v
              components[nresult] = ∅
          <b>else if</b> nresult < result <b>then</b>
              components[nresult] = v ∪ components[nresult] ∪ components[result]
              components[result] = ∅
          <b>else</b>
              components[result] = v ∪ components[nresult] ∪ components[result]
              components[nresult] = ∅

          result = min(result, nresult)
      <b>else</b>
          nresult = visited[n];

          <b>if</b> nresult < result <b>then</b>
              components[nresult] = v ∪ components[nresult] ∪ components[result]
              components[result] = ∅
    
          result = min(result, nresult)

  <b>if</b> index = 1 <b>then</b>
    Output v as biconnected component</pre>
