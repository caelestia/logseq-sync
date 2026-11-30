- In general, we have a universal property and a direct construction of normalization from taking integral closure on affine charts.
- Here, we compute the example of the normalization of the following nodal cubic:
  $$f = y^2 - x^2(x+1)$$
- Integral closure. The equation can be written as $(y/x)^2=x+1$, which implies that $t:=y/x$ is in the integral closure of $k[x,y]/(f)$, and further observe that
  $$x = t^2-1,\quad y = tx = t^3-t.$$
- This implies the normalization of the affine curve is given by
  $$k[x,y]/(f) \hookrightarrow k[t].$$
- Projective version. We want a description for the normalization of $\Proj k[x,y,z]/(F)$, where
  $$F = y^2z - x^2(x+z)$$
- No need to change the substitution, we still put $t=y/x$. Again
  $$t^2 = \frac xz + 1$$
  in the chart $z\neq0$.
- This implies that $t$ is of the form $u/v$, where $u$, $v$ are homogeneous elements (and $\sqrt{(v)}=\sqrt{(z)}$).
- We need to solve
  $$\begin{align*}
  \frac xz = t^2-1 = \frac{u^2-v^2}{v^2}, \\
  \frac yz = t^3-t = \frac{u^3-uv^2}{v^3},
  \end{align*}$$
- Clearly, one solution is given by $x = u^2v-v^3$, $y=u^3-uv^2$ and $z=v^3$. These are all homogeneous of degree $3$ in $k[u,v]$, thus we obtain an injective graded map from $k[x,y,z]/(F)$ into the 3rd Veronese subring of $k[u,v]$.
- This is defined as follows: The $n$-th Veronese subring of a graded ring $A$ is
  $$A^{(n)} := \bigoplus_{d\geq0} A_{dn}.$$
- We conclude by the following observation: $A^{(n)} \hookrightarrow A$ induces an isomorphism between $\Proj$ schemes.
	- Proof. Clearly, any prime ideal that contains everything of degree $dn$, $d>0$, must contain the entire $A_+$. So we get the scheme map, which on points is just intersecting with the subring. This is clearly an isomorphism on distinguished opens.