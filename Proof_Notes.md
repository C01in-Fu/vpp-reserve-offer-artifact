# Proof notes: fixed reserve offers for battery fleets

Companion to *Certifying Fixed Reserve Offers for Battery Fleets in Virtual Power Plants*. These notes expand four proofs and interpret the dispatch decisions in Section VII-C. The proofs establish the bounds under the stated assumptions. The scripts check individual instances. The submitted manuscript and the [v1.0.2 reproducibility archive](https://github.com/C01in-Fu/vpp-reserve-offer-artifact/releases/tag/v1.0.2) remain unchanged.

- [What a rejection core adds](#what-a-rejection-core-adds)
- [Theorem 1, Section III: one-way dispatch (proof route)](#theorem-1-one-way-dispatch-proof-route)
- 🧮 [Theorem 2, Section IV-C: two batteries and arbitrary depth](#theorem-2-two-batteries-and-arbitrary-depth)
- 🧮 [Theorem 3, Section IV-D: the sharp three-stage bound](#theorem-3-the-sharp-three-stage-bound)
- [Theorem 4, Section IV: capacity scaling (proof route)](#theorem-4-capacity-scaling-proof-route)
- [Theorem 5, Section VI-A: capacity gap under deletion (proof route)](#theorem-5-capacity-gap-under-deletion-proof-route)
- [Theorem 6, Section VI-B: the heterogeneous two-block test (proof route)](#theorem-6-the-heterogeneous-two-block-test-proof-route)
- 🧮 [Theorem 7, Section VI-C: parity witnesses for integer commands](#theorem-7-parity-witnesses-for-two-period-integer-commands)
- 🧮 [Theorem 8, Section VI-D: one-tick deletion effect](#theorem-8-a-one-tick-deletion-effect-at-a-fixed-first-total)
- 📊 **[Redispatch or reassess the offer? (Section VII-C)](#redispatch-or-reassess-the-offer-section-vii-c)**

🧮 **Full proof.** Unmarked theorem entries are short proof routes.

## Notation at a glance

| Symbols | Meaning |
| --- | --- |
| $n$, $H$, $v$, $E$ | Number of batteries, maximum number of actions on a path (including the terminal action), observed-history node, and set of retained paths. |
| $q$, $Q_E$, $Q$ | Fixed reserve offer, largest feasible offer after reoptimizing on $E$ with the original histories and initial state, and largest feasible offer on the full tree, respectively. |
| $p_i$, $x_i$, $x_i^+$ (continuous model) | Battery $i$'s signed energy exchange (MWh, positive for discharge) and its deliverable energy before and after the action. |
| $U_i$, $r_i$, $B$, $b$ (continuous model) | Stock ceiling, charging efficiency, initial cumulative charging allowance per path, and its remaining balance. |
| $g=a_vq$ (continuous model) | Lower edge of the net export band at node $v$, in MWh. The continuous proofs can take the net export to equal this lower edge. |
| $V_H$, $K_n(H)$ | Theorem 2's sharp two-battery bound and the maximum core size for $n$ batteries at height at most $H$. Theorem 3 gives $K_n(3)=n^2$. Both count paths, not capacity. |
| $x_i$, $g$ (Theorems 7–8) | Battery $i$'s shared first-period discharge and the fleet's first-period discharge total $g=\sum_i x_i$, in whole command ticks. Theorem 8 fixes $g$. |

In the Section VII-C panel, redispatch keeps $q$ fixed and changes the battery allocation. Reassessing the offer instead changes $q$. The panel's 25 kW offer grid is separate from the device-command grid in Theorems 7–8.

## What a rejection core adds

[Exact aggregation](https://doi.org/10.1109/TSG.2022.3179998) characterizes feasible aggregate operation. [Adjustable robust optimization](https://doi.org/10.1287/ijoc.2022.0086) allows decisions to adapt as information arrives. [Essential sets](https://arxiv.org/abs/1910.07672) identify scenarios that determine an optimization result. For a fixed reserve offer, a full-tree solve decides feasibility. If it rejects the offer, which complete paths suffice to establish that rejection even after dispatch is reoptimized?

We retain the original observation histories on the selected paths. A rejection core rules out the offer, and removing any one of its paths restores feasibility on the remaining paths of that core. This inclusion-minimality need not imply minimum cardinality or preservation of the exact capacity.

Theorems 2 and 3 determine the largest possible core size under their respective continuous storage models. The sharp bounds are $V_H$ for two batteries over at most $H$ actions and $n^2$ for $n\ge 2$ batteries over three actions. Each construction attains its bound with fixed lossy charging efficiencies and a positive pathwise charging allowance or no cap. Every path in the constructed tree is indispensable. With integer commands, Theorem 7 gives exact maximum sizes for two to six batteries in the two-period model. Theorem 8 identifies precisely when deleting one path raises the guaranteed terminal delivery by one command increment in the symmetric model at a fixed first total.

## Theorem 1: one-way dispatch (proof route)

Start with Lemma 1 in Section III. Along a path, the cumulative request and forced discharge give necessary stock tests for a bid feasible on that path alone. Label the batteries once so that $x_0\le y_0$. Lemma 2 uses doubled units to construct one causal policy for half the bid, tracking the stocks and charging budget at each history. In this constructed policy, the second battery never charges. In the sharp example, either battery can be called alone at the end. A transfer chosen before that disclosure must support both possibilities, which gives the factor of one half.

## Theorem 2: two batteries and arbitrary depth

The proof projects the common power split onto stock constraints, counts the paths supporting those constraints, and constructs a tree attaining the bound. The count measures how many paths a rejection can require. The size of a capacity reduction is a separate question.

### 1. Statement and model

A restriction to a set of leaves keeps the original histories, device limits, action times, and unary nodes on those paths; the controller may reoptimize its policy. A rejection core is an infeasible restriction for which every proper restriction is feasible. In a tree of height at most $H$ (counting actions, including the terminal action), every two-battery core has at most $V_H$ leaves, where

$$
V_{2j+1}=3\cdot 2^j-2\quad(j\ge0),\qquad
V_{2j}=2^{j+1}-2\quad(j\ge1).
$$

The upper bound allows any fixed charging factors $0<r_1,r_2\le1$, with or without a cumulative charging allowance. For any fixed $0<r_1,r_2<1$, any positive prescribed allowance (or no cap), and a bid cap of at least 4 MW, a construction below attains the bound at a bid of 4 MW. A 0.2 MW bid grid contains this bid; the device actions remain continuous.

At a history, let $p_i$ denote energy exchange, positive for discharge. The stock evolves as $x_i^+=x_i-f_i(p_i)$, where $f_i(p)=\max(p,r_i p)$ and $0\le x_i,x_i^+\le U_i$. The device bounds are $-C_i\le p_i\le D_i$, and the charging debit is $\sum_i[-p_i]_+$, with $[a]_+=\max(a,0)$. It may not exceed the local cap $\kappa$ or the remaining allowance $b$, when capped. Mutually exclusive children inherit the same post-action state and allowance; their charges are not added across branches. The factors $r_i$ and stock ceilings $U_i$ are fixed across the tree.

The nonnegative lower edge of the export band at a node is $g=a_vq$. It suffices to use exact export $g$. For completeness, this follows from the continuous repair argument. Represent an admissible action, or a relaxed action with nonnegative charges and discharges, by $c_i,d_i$ with stock increment $r_i c_i-d_i$. From physical incoming stocks and allowance dominating those of the relaxed policy, cancel $m_i=\min(c_i,d_i)$ on each unit. This leaves export unchanged, decreases debit, and raises the new stock relative to the relaxed post-stock by at least $(1-r_i)m_i$. Trim any remaining charge that would overflow a ceiling. Its resulting stock is the smaller of $U_i$ and its pre-trim value, both at least the relaxed post-stock; its debit only falls. Write $D$ and $C'$ for the remaining gross discharge and trimmed gross charge. Since $D-C'\ge g\ge0$, reduce all discharges proportionally by replacing each with $(g+C')/D$ times its current value if $D>0$. For $D=0$, necessarily $g=C'=0$. A unit still discharging is not charging, so this raises its post-stock toward, but not beyond, its incoming stock. The repaired state and remaining allowance therefore dominate the relaxed values at all children. Apply this argument by induction, starting from the same incoming state at the root. Exact export meets the original band. In the reverse direction, a physical action is a relaxed action with $c_i=[-p_i]_+$ and $d_i=[p_i]_+$.

### 2. Eliminate the common split while omitting upper stock ceilings

Write $z=p_1$ and $p_2=g-z$. Before stock and cumulative limits, the interval of admissible splits is

$$
I=[L,R],\qquad
L=\max(g-D_2,-C_1,-\kappa),\quad
R=\min(D_1,g+C_2,g+\kappa).
$$

For a nonsingleton core every single path is feasible, so $I$ is nonempty at every retained node. An empty interval would itself reject a singleton. For state $s=(x_1,x_2,b)$ the increment is

$$
h(z)=\left(-f_1(z),-f_2(g-z),-[-z]_+-[z-g]_+\right).
$$

If there is no cumulative cap, omit $b$ and the last coordinate. In increasing order of $z$, the three affine pieces, separated by $0$ and $g$, have slopes

$$
S_A=(-r_1,1,1),\qquad
S_M=(-1,1,0),\qquad
S_C=(-1,r_2,-1).
$$

They are componentwise nonincreasing. Omit zero-length pieces when forming slope tests. In particular, if $g=0$ there is no positive-length middle piece, although $S_M$ remains a useful vector for the count.

Temporarily omit the upper stock ceilings, keeping nonnegativity of all stocks and of the budget if present. At each node, collect all incoming inequalities of its children and the local post-state nonnegativity tests. At a terminal there are only the local tests. Write the resulting post-state rows as $n_i^\top(s+h(z))\ge t_i$, with nonzero $n_i\ge0$. The slack
$F_i(z)=n_i^\top(s+h(z))-t_i$ is continuous, concave, and piecewise affine in $z$.

The following finite set of incoming inequalities is equivalent, for nonnegative incoming states, to a common split satisfying all post-state rows.

* For each row $(n_i,t_i)$, keep $n_i^\top s\ge t_i-\max_{z\in I}n_i^\top h(z)$.
* On every affine piece of positive length in $I$, for each pair with $a_i=n_i^\top S<0<a_j=n_j^\top S$, set $\lambda=a_j/(a_j-a_i)$. Keep $n^\top s\ge t-\max_{z\in I}n^\top h(z)$ for $n=\lambda n_i+(1-\lambda)n_j$ and $t=\lambda t_i+(1-\lambda)t_j$. The maximum is over all of $I$, not just the piece used to choose the multipliers.

A feasible split implies these inequalities. Conversely, the single-row tests make every $I_i=\{z\in I:F_i(z)\ge0\}$ a nonempty closed interval. If these intervals have no common point, choose a left interval ending at $u$ and a right interval starting at $\ell>u$. Both slacks are negative between $u$ and $\ell$. At a point $z$ in this gap away from breakpoints, concavity bounds the left slack's slope above by the negative secant slope from $u$ to $z$, and the right slack's slope below by the positive secant slope from $z$ to $\ell$. The prescribed positive combination of the two slacks has slope zero in a neighborhood of $z$. As a concave function, it attains its global maximum there, but its value there is negative. This contradicts the paired test. If $I$ is a singleton, the single tests already check its only point. Applying this construction from the terminals up proves exact projection for the ceiling-free tree. A successful split supplies a common post-state, from which policies may differ only after the observed histories diverge.

### 3. Preserve the supporting paths and restore the ceilings

**Support invariant.** Give a local row one tag, chosen to be any descendant leaf through that node. An inequality projected from one row inherits its tags, and a pair takes their union. Every projected row remains necessary for any restriction containing its tags. In fact, the retained paths preserve the original local interval, and the source rows, by induction, are necessary at the same post-state produced by the newly optimized common split. Their positive combination and the same interval maximum imply the original row. No re-projection of the restriction is needed. This also explains why retaining the original timing and unary nodes matters.

**Stock-axis invariant.** A strictly positive combination of nonnegative normals can be supported on a single coordinate only if both parents are supported on that same coordinate. Two positive multiples of a coordinate vector cannot have opposite strict slopes. Thus stock-axis rows arise by single-row projections from a local stock test and have one tag. Normalize such a row to $x_i\ge t$. The tagged path is physically feasible by the nonsingleton-core assumption; at the retained history its physical stock lies in $[0,U_i]$ and satisfies the tagged row. Hence $t\le U_i$. This uses the tagged path only to bound the threshold, not as a dispatch to follow.

For a mixed normal born by slope cancellation, $n^\top S=0$ on one regime implies $n^\top S_A\ge0\ge n^\top S_C$ because $S_A\ge S\ge S_C$ and $n\ge0$. These signs persist under single-row inheritance because efficiencies are fixed. The budget axis directly has outer slopes $1$ and $-1$. Thus every row except a stock-axis row obeys these outer-slope signs.

**Ceiling restoration.** Start from a physical incoming state satisfying the projected rows at a history. Use the ceiling-free projection to select a split satisfying all child rows and local nonnegativity. At most one stock can overflow because $g\ge0$ rules out both units charging at once.

* If unit 1 overflows, $z<0$. Increase $z$ toward zero until $z'=(x_1-U_1)/r_1$ and the new stock is $U_1$. This is between $z$ and zero and remains in $I$ because $R\ge0$. Its stock-axis rows hold by the threshold bound. Unit 2's stock and the budget weakly increase, so their axis rows remain satisfied. All mixed slacks change by $(z'-z)n^\top S_A\ge0$.
* If unit 2 overflows, $z>g$. Decrease $z$ to $z'=g+(U_2-x_2)/r_2$, between $g$ and $z$, which remains in $I$ since $L\le g$. Unit 2 reaches $U_2$, and unit 1's stock and the budget weakly increase. The mixed slacks change by $(z'-z)n^\top S_C\ge0$.

The other unit still discharges or idles and cannot rise above its incoming stock. Thus the child rows and all physical boxes hold simultaneously. Repeating the repair gives one physical policy on the entire retained tree. Consequently, physical infeasibility in a nonsingleton core implies a violated projected root row. The row must carry every core leaf, since otherwise its tags alone give an infeasible proper restriction. If the initial observation leads to a forest of distinct roots, an infeasible root subtree already suffices; minimality reduces the argument to that root.

### 4. Count the tags

Let $V_h$ majorize all tag counts at height at most $h$, and $T_h$ majorize tag counts for rows with $n^\top S_M\ne0$. At height one every local row uses the only leaf, hence $T_1=V_1=1$. At a higher node:

| Operation | Tag-count argument |
| --- | --- |
| Single projection | The normal and its tag set are unchanged. |
| Pair on $S_A$ | Only stock axis 1 can have negative slope. Its tag costs one, and the other parent costs at most $V_{h-1}$. |
| Pair on $S_C$ | Only stock axis 2 can have positive slope, giving the same bound. |
| Pair on $S_M$ | Both parents have nonzero middle slope, so the union costs at most $2T_{h-1}$. The new row has zero middle slope. |

A local test always costs one tag. Unions do not double-count an overlapping leaf. Thus nondecreasing majorants are given by

$$
T_h=1+V_{h-1},\qquad
V_h=\max(T_h,2T_{h-1})\quad(h\ge2).
$$

At $h=2$ the two arguments of the maximum coincide. At $h\ge3$, if $V_{h-1}=2T_{h-2}$, then $V_{h-1}\le2V_{h-2}$, and
$2T_{h-1}-T_h=1+2V_{h-2}-V_{h-1}\ge1$.
By induction $V_h=2T_{h-1}=2+2V_{h-2}$ for $h\ge3$. Solving this recurrence from $V_1=1,V_2=2$ gives the stated even and odd formulas.

### 5. A construction attaining the bound

Fix $H\ge2$, $0<r_1,r_2<1$, and one-hour actions. Start at $(2,2)$ MWh with both ceilings 4 MWh. Choose

$$
0<\tau\le\frac1{4H},\qquad
2H\tau\le B\ \text{if an allowance is imposed},\qquad
\delta=\min(r_1,r_2,1-r_1,1-r_2),\qquad K=1+\frac2\delta,
$$

and $0<\eta\le\delta\tau/(4K^{H-2})$. A reference trajectory starts from $(2+\eta,2+\eta)$ and supplies the following **exact** calls at the 4 MW test bid. At other bids each call is scaled by $q/4$, with no change to limits or observations.

| Node type | Allowed device exchanges $(p_1,p_2)$ | Reference exchanges at 4 MW | Exact call at 4 MW |
| --- | --- | --- | --- |
| $A$ | $[-2\tau,0]\times[0,2\tau]$ | $(-\tau,\tau)$ | $0$ |
| $M$ | $[0,2\tau]\times[0,2\tau]$ | $(\tau,\tau)$ | $2\tau$ |
| $C$ | $[0,2\tau]\times[-2\tau,0]$ | $(\tau,-\tau)$ | $0$ |
| $X$ | $[0,4]\times\{0\}$ | $(x_1^*,0)$ | $x_1^*$ |
| $Y$ | $\{0\}\times[0,4]$ | $(0,x_2^*)$ | $x_2^*$ |

Here $x_i^*$ is the reference stock **entering that particular terminal history**, after all the original ancestors. Set the local charge cap to $2\tau$ on $A,C$ and zero elsewhere. Each interior reference change has magnitude at most $\tau$ in each stock. At any terminal the reference stocks lie between $2+\eta-(H-1)\tau$ and $2+\eta+(H-1)\tau$, strictly within $(0,4)$, so the terminal ratings cover the calls. Once generated, these node calls and limits are fixed, including when a leaf is deleted.

The root is $M_H$. At height two, each of $A_2,M_2,C_2$ has children $X,Y$. At height $h>2$, use

$$
M_h:(A_{h-1},C_{h-1}),\qquad
A_h:(X,M_{h-1}),\qquad C_h:(M_{h-1},Y).
$$

The continuation type is revealed at its node; if two terminal types could otherwise have identical observations, their permitted devices distinguish them. Each descendant is a separate history even when its type repeats. The root has two leaves at height two and four at height three; for $h\ge4$ its number satisfies $m_h=2+2m_{h-2}$. Thus $M_H$ has $V_H$ leaves.

#### 5.1 Intact-tree infeasibility at 4 MW

Let $w=x-x^*$ be the stock deviation from the reference at a history. Use stock normals
$m_A=(1,r_1)$, $m_M=(1,1)$, $m_C=(r_2,1)$,
$m_X=(1,0)$, and $m_Y=(0,1)$.
If a node of type $v$ uses a split $z=z^*+d$ at the 4 MW bid, its prescribed signs and exact export give $w^+=w+S_vd$, now using only the two stock entries of $S_v$. Terminals require $m_X^\top w\ge0$ or $m_Y^\top w\ge0$, respectively.

In each row of the following table the coefficients multiply the left and right child normals. Their weighted sum equals the parent normal up to a positive scalar and annihilates the indicated parent slope. In every row the child's slope on the left is strictly negative and that on the right is strictly positive.

| Parent | Children | Left multiplier | Right multiplier | Resulting normal |
| --- | --- | ---: | ---: | --- |
| $A_2$ | $X,Y$ | $1$ | $r_1$ | $m_A$ |
| $M_2$ | $X,Y$ | $1$ | $1$ | $m_M$ |
| $C_2$ | $X,Y$ | $r_2$ | $1$ | $m_C$ |
| $A_h$, $h>2$ | $X,M$ | $1-r_1$ | $r_1$ | $m_A$ |
| $M_h$, $h>2$ | $A,C$ | $1-r_2$ | $1-r_1$ | $(1-r_1r_2)m_M$ |
| $C_h$, $h>2$ | $M,Y$ | $r_2$ | $1-r_2$ | $m_C$ |

If both child subtrees are intact, they require their incoming inequalities at the same $w^+$. Their positive combination cancels $d$ and proves $m_v^\top w\ge0$ at the parent. Induction establishes these incoming requirements at every intact subtree. At the root, however, $w=(-\eta,-\eta)$ and $m_M^\top w=-2\eta<0$. This is a fixed-bid rejection certificate, not a claim based on the numerical failure of a candidate command.

#### 5.2 A physical policy after every single-leaf deletion

Fix a deleted leaf. At each visited interior node choose the child off the deletion path if the node is on that path; otherwise choose either child. For the chosen normal $m$, prescribe

$$
d=-\frac{m^\top w}{m^\top S_v},\qquad
p=p^*+(d,-d).
$$

The chosen intact child receives $m^\top w^+=0$. If both children are intact, the current node has nonnegative parent slack by induction. The table then writes a positive multiple of that slack as the sum of the two child slacks with positive weights. The chosen term is zero, so the other child slack is nonnegative. On the deletion path there is no need to enforce the original incoming requirement of the damaged child. Continue into that child only if it still has a retained descendant. This gives one split per retained history, not one independently selected split per surviving path.

The table also shows that every denominator has magnitude at least $\delta$. With $\|m\|_1\le2$ and $\|S_v\|_\infty\le1$,

$$
|d|\le \frac{2}{\delta}\|w\|_\infty,
\qquad
\|w+S_vd\|_\infty\le K\|w\|_\infty.
$$

The initial deviation has norm $\eta$. An interior node has depth at most $H-2$, so its correction is at most $2K^{H-2}\eta/\delta\le\tau/2$. Consequently both magnitudes remain in $[\tau/2,3\tau/2]$ with the prescribed signs. This justifies using the signed affine update in the induction and satisfies the per-device ratings and local gross-charge cap. Before a terminal each physical stock stays in $[2-3(H-1)\tau/2,2+3(H-1)\tau/2]\subset(0,4)$. Each path spends at most $3(H-1)\tau/2\le B$ when capped. At a retained terminal the named device has at least its reference stock by the axis inequality; it delivers the fixed call within rating, with nonnegative remaining stock. Thus every single deletion is feasible. Every proper restriction inherits such a policy. Together with strict rejection on the intact tree, this makes all $V_H$ leaves indispensable.

#### 5.3 The exact continuous ceiling and the one-action case

Compare a policy at bid $q$ to the reference scaled by $q/4$. The same signed-affine differences and normal-cancellation table give the necessary root test

$$
4\ \ge\ (1+\eta/2)q.
$$

Indeed the physical initial total is 4 MWh and the scaled reference initial total is $(4+2\eta)q/4$ MWh. The necessary test uses the scaled reference as a comparison trajectory; its own feasibility is not assumed when deriving the inequality. At $q=4/(1+\eta/2)$ the scaled reference starts at $(2,2)$, delivers every scaled call, and remains within all fixed limits and the budget since its scale is below one. The ceiling is attained. For $H=1$, a single unavailable fleet and a positive call give a one-leaf core. The strictly lossy, positive-allowance assumptions are used for this matching construction, not for the upper bound. Neither the count nor this construction yields a positive lower bound on capacity loss: for fixed $H,r_1,r_2,\tau$, $\eta$ can be made arbitrarily small.

### 6. Worked check: six leaves at height four

Take $r_1=r_2=1/2$, $\tau=1/16$, $\eta=1/3200$, and $B=1/2$ MWh. Write path histories by concatenating node labels, and express energies here in units of $1/3200$ MWh. The six terminal histories are $MAX,MAMX,MAMY,MCMX,MCMY,MCY$. The actual initial stocks are $(6400,6400)$. The root and both second $M$ nodes call 400 each. The two terminal calls under $MAM$ are 6101 and 5801; under $MCM$ they are 5801 and 6101. The direct $MAX$ and $MCY$ calls are 6301.

The intact subtree at $MAM$ requires incoming total $6101+5801+400=12302$; the analogous condition holds at $MCM$. Combine the $MAX$ requirement with the $MAM$ total across the transfer at $MA$ to get $x_1+x_2/2\ge(6301+12302)/2$ at $MA$ entry. At $MC$ the mirrored inequality is $x_1/2+x_2\ge(12302+6301)/2$. Both apply to the shared post-root stock, whose total would have to be at least 12402. Its actual total is $12800-400=12400$. This rejects 4 MW; the general formula gives the exact ceiling $25600/6401$ MW.

For one deletion witness, remove $MAX$ and discharge $(203,197)$ at the root, leaving $(6197,6203)$. At $MA$ take $(-196,196)$ to reach $(6295,6007)$. At $MAM$ take $(194,206)$, leaving $(6101,5801)$, exactly the two required stocks. On the other branch take $(196,-196)$ at $MC$ to reach $(6001,6301)$, then follow the reference on that branch. Each retained terminal is served. The actual path debit is no more than 196 in the scaled energy units, far below the allowance of 1600. Section 5.2 supplies the corresponding policy rule for every other deletion.

### 7. What finite checks do and do not establish

The release ZIP includes the historical exact checker `base/historical/sharp/verify_sharp.py` (12 trees, 164 single-leaf deletion policies, and 4,772 retained-path replays), and the independent instance checker `base/proof/check_T2_exact.py`.

In the extracted ZIP, find `t2_historical` and `t2_independent` under §IV-C in `audit_map.md`. From the ZIP root, run:

```sh
python -I -S -B -X utf8 base/historical/sharp/verify_sharp.py
python -I -S -B -X utf8 base/proof/check_T2_exact.py
```

Compare the first command’s JSON output with `base/historical/sharp/receipt.json`. The second checks 96 parameter fixtures, including 1,608 single-leaf deletion policies.

**Dispatch implication.** Two batteries can pass every path separately and still have no common power split at a shared history. The bound limits the size of a rejection witness; checking an arbitrary sample of that size does not certify the offer.

## Theorem 3: the sharp three-stage bound

For $n\ge2$ and arbitrary fixed $0<r_i<1$, Theorem 3 establishes $K_n(3)=n^2$ with local charging caps and either no path cap or a prescribed $B>0$. In the construction attaining the bound, the first dispatch precedes both disclosures. The second action reveals which unit $k$ can receive charge. The third reveals which unit $j$ has the large discharge rating. Deleting a leaf preserves the histories, action times, and limits of all retained paths.

### Upper bound: at most two levels of $n$ choices

**Exact lower-edge repair.** Write the device exchange as $p_i=d_i-c_i$, temporarily allowing simultaneous nonnegative charge and discharge within the ratings. A relaxed node requires net export at least its lower edge $g\ge0$, has stock increment $r_ic_i-d_i$, and debits $\sum_i c_i$ from the charge allowance. If physical incoming stocks and balance dominate the relaxed ones, cancel $\min(c_i,d_i)$ from both actions on each unit. This leaves export unchanged, raises the post-stock by an additional $(1-r_i)\min(c_i,d_i)$, and lowers the charge debit. Trim each remaining charge so that it does not overflow $U_i$; the resulting stock is the smaller of $U_i$ and the untrimmed value, both at least the relaxed post-stock. After trimming, gross discharge $D$ and gross charge $C'$ satisfy $D-C'\ge g$. If $D>0$, multiply each discharge by $(g+C')/D$; if $D=0$, then $g=C'=0$. This gives exact export $g$. Any still-discharging unit was not charging, so the reduction raises its stock toward, but not beyond, its incoming stock. The repaired post-stocks and remaining balance still dominate the relaxed values. Apply this at each retained history, copying the same repaired state to all its children. Conversely, a physical exact-export action gives a relaxed action by taking the positive and negative parts of $p_i$.

**Convexity with the first action fixed.** For a nonempty selection of paths through one child of a first history with fixed incoming state $(x,b)$, collect the relaxed constraints on those paths and their shared first action. At the first action also impose

$$
\sum_i p_i=g,\qquad p_i=d_i-c_i,\qquad p_i\ge (x_i-U_i)/r_i.
$$

The last inequality prevents overflow after cancellation at the first action: for $p_i<0$ the physical stock is $x_i-r_ip_i$, and for $p_i\ge0$ it cannot exceed $x_i$. The feasible set of first exchanges $p$ is a convex projection of these linear constraints, and it is **exactly** the set of physical first exchanges that extend to the selected paths. A physical continuation supplies a relaxed witness. In the reverse direction cancel simultaneous charge and discharge at the first action; the physical post-stocks dominate the feasible relaxed post-stocks and are below their ceilings. There is no trim or export rescaling at the first action, so $p$ stays fixed. The physical remaining balance also dominates. Repair below the first action as above. In particular, fixing $p$ fixes the physical stocks and remaining allowance passed to every child, even when the projected sets use different relaxed witnesses.

**Induction.** Consider a rejected tree of height at most $h$. An infeasible one-action tree already gives a one-leaf witness. If the first observations split the tree into a forest, feasibility can be tested separately at each observed root; take a failing one. A first action infeasible by itself likewise gives a one-leaf witness. Otherwise, for $h\ge2$, at each child take the projections for all its nonempty restrictions of at most $n^{h-2}$ leaves. If these projections shared a first exchange, each such restriction would be feasible from the same physical child state. By induction each full child would then be feasible: any infeasible child would have a witness of at most $n^{h-2}$ leaves. Combining the child policies with the shared first action would make the full tree feasible. The intersection is therefore empty. Helly's theorem in the affine hyperplane $\sum_i p_i=g$, of dimension $n-1$, selects at most $n$ projections with empty intersection. The union of the selected restrictions contains at most $n\cdot n^{h-2}$ leaves and is infeasible, since a policy on that union would give a first exchange in all the selected projections. A core cannot have a proper infeasible restriction. At $h=3$, this gives $K_n(3)\le n^2$.

### Sharpness: a tree with $n^2$ indispensable leaves

All actions last one hour, with stock ceilings $4$ MWh and a $4$ MW test bid. Write

$$
0<\tau\le \frac1{4n},\qquad g=\frac{(n-1)\tau}{2},\qquad
h_i=\frac{r_i}{1-r_i},\qquad L_0=1+\sum_i h_i,\qquad
\epsilon=\frac{\tau\min_i r_i}{4L_0}.
$$

If a path cap is prescribed, choose $\tau$ small enough that $2(n-1)\tau\le B$. Initially each unit holds $2-\epsilon/n$. The common positive lower-edge calls at the test bid are $n\tau$, $g$, and $9/4$; at another bid they scale with the bid. We can use exact lower edges by the repair argument. The limits and observation structure at the test bid are:

| Action | What is known | Allowed exchanges |
| --- | --- | --- |
| First | Neither $k$ nor $j$ | Each unit can discharge up to $2\tau$; no charging. |
| Second | Receiver $k$ | Unit $k$ may charge up to $4g$ but not discharge. Each other unit may discharge up to $2\tau$ but not charge. The gross-charge cap is $4g$. |
| Third | Receiver $k$ and named unit $j$ | No charging; unit $j$ can discharge up to $4$, and every other unit up to $(9/4-t_{kj})/(n-1)$. |

The $n$ choices at each of the last two actions give $n^2$ leaves $(k,j)$. Define the terminal thresholds by

$$
t_{kj}=2-2\tau\quad(j\ne k),\qquad t_{kk}=2-\tau+r_k g.
$$

The $n-1$ small ratings at terminal $(k,j)$ sum to $9/4-t_{kj}$. Thus the named unit must enter that terminal with stock at least $t_{kj}$. This necessity holds regardless of how its helpers divide their discharges. The ratings are nonnegative: $t_{kj}<9/4$ because $g<1/8$ and $r_k<1$. Each small rating is at most $(1/4+2\tau)/(n-1)\le1/2$.

**Why the full tree rejects.** Let $w_i$ be the deviation of the post-first-action stock from $s^*=2-\tau$. Since the first action discharges $n\tau$ in total and cannot charge, $\sum_i w_i=-\epsilon$. At the second action on branch $k$, weight the receiver stock by $1/r_k$ and all donor stocks by one. If the donors deliver $D$ and the receiver charges $C$, this weighted sum decreases by $D-C=g$. The threshold vector $(t_{k1},\dots,t_{kn})$ has the same weighted decrease from the reference vector $(s^*,\dots,s^*)$: the donors lose $(n-1)\tau=2g$ and the weighted receiver gains $g$. Since the $n$ intact terminal children all inherit the same second-action stocks, each component must reach its threshold. Consequently

$$
\frac{w_k}{r_k}+\sum_{i\ne k} w_i\ge0
\quad\Longleftrightarrow\quad w_k\ge h_k\epsilon.
$$

The full tree imposes this for every $k$, contradicting $\sum_iw_i=-\epsilon$.

**Why every single deletion passes.** Remove $(k,j)$ and choose a new common first action with

$$
w_i=h_i\epsilon\ (i\ne k),\qquad w_k=(h_k-L_0)\epsilon,
\qquad p_i=\tau-\epsilon/n-w_i.
$$

These deviations sum to $-\epsilon$, so the first-action discharges sum to $n\tau$ and leave stocks $s^*+w_i$. At second-action branch $b$, start by discharging $\tau+w_i$ from every donor $i\ne b$. Charge receiver $b$ by the total donor discharge minus $g$, namely $g+\sum_{i\ne b}w_i$. Each donor reaches $2-2\tau$. The receiver's deviation from $t_{bb}$ is

$$
w_b+r_b\sum_{i\ne b}w_i
=(1-r_b)w_b-r_b\epsilon.
$$

This is zero for $b\ne k$ and equals $-(1-r_k)L_0\epsilon$ for $b=k$. Thus only branch $k$ needs attention:

- **Deleted leaf names the receiver ($j=k$).** Leave the second action unchanged. The only stock below its named threshold is receiver $k$'s, and its high-demand terminal is the one deleted.
- **Deleted leaf names a donor ($j\ne k$).** On branch $k$ alone, increase donor $j$'s discharge and receiver $k$'s charge by the same amount $\Delta=L_0\epsilon/h_k$. The net call stays $g$. Receiver $k$ gains $r_k\Delta=(1-r_k)L_0\epsilon$, exactly eliminating the deficit. Only donor $j$ drops below its named threshold, and its high-demand terminal has been deleted.

These are one first dispatch for the entire retained tree and one second dispatch per observed receiver branch, not separate second dispatches for different future $j$.

**Physical bounds and terminal dispatch.** The parameter choice gives $|w_i|\le L_0\epsilon\le\tau/4$ and $\Delta=(\tau/4)(\min_i r_i/r_k)(1-r_k)\le\tau/4$. Thus first discharges and second-action donor discharges, including the adjusted donor, all lie in $[\tau/2,3\tau/2]\subset[0,2\tau]$. With $n-1$ donors, their total lies in $[g,3g]$, so the receiver charge lies in $[0,2g]$. It meets both the local cap $4g$ and, when present, the path cap $B$. No other action charges. Stocks before and after the first two actions are at least $2-\epsilon/n-3\tau>1$, since a device discharges at most $3\tau$ across those actions; they are at most $2+2g<4$. At a retained terminal $(b,i)$, dispatch $t_{bi}$ from the named unit and its small rating from every other unit. The named unit has the required stock and its rating is $4$; the other units each have stock above $1$ and need at most $1/2$. The total is exactly $9/4$, no stock goes negative, and discharging cannot overflow a ceiling.

Every single deletion therefore passes, and every smaller restriction inherits a feasible policy. Together with full-tree rejection, this proves that the constructed tree is a core of size $n^2$. The count concerns how many paths a fixed-bid rejection can require, not the size of any capacity loss.

**Dispatch implication.** When the controller chooses how much to charge the revealed receiver, it must still cover every possible delivery unit. The construction requires all $n^2$ receiver–target pairs to rule out the offer.

### How this relates to the experiments

**Two batteries over three actions (Section V).** The 1,000-tree study compares offers with and without lossy charging and checks when separately feasible paths still conflict.

**Three-action replay (36 libraries, Section VII-C).** Scenario selection admitted an infeasible offer in two 50-battery libraries on the 25 kW grid, both with and without charging. Neither study estimates the frequency of a core of size $n^2$. The separate two-period, discharge-only replay is not a Theorem 3 check.

In the ZIP, look up `r47_exact`, `r47_lp`, and `r47_nocharge` for the two-battery study; `three_action_receipt` for the archived three-action summary; `r63_recovered_certificates` for the two exact rejection witnesses; and `original_36_three_action` for the full three-action rerun.

### Reproduce finite checks

From the extracted v1.0.2 ZIP root, use the Section IV-D entries in `audit_map.md`:

| Audit entry | Run |
| --- | --- |
| `t3_historical` | `python -I -S -B -X utf8 base/historical/n3/common_profile.py --exact-only` |
| `t3_independent` | `python -I -S -B -X utf8 base/proof/check_T3_exact.py` |
| `t3_named_witnesses` | `python -I -S -B -X utf8 extra/theorem3/check_theorem3_witnesses.py` |

The first check replays 27 exact rejections and 1,152 single deletions. The second covers 33 fixtures and 2,352 deletions. The last gives fully named rational examples for two and three batteries.

## Theorem 4: capacity scaling (proof route)

In Section IV, let $m$ be the smaller of the number of leaves and $K_n(H)$. On any set of at most $m$ paths, average the individual policies at $Q_1$, extending each by idling off its path. Each retained history then receives at least the lower-edge request for $Q_1/m$. The repair lemma in Section II makes this average physical. A full-tree rejection would require a core of at most $m$ paths, contradicting these tests. For the matching order of growth, the source divides its energy among potential successors before the next source is disclosed; normalizing by accumulated charging factors lets the proof account for the energy reaching each retained terminal path. For each fixed depth $H\ge 2$, the construction matches the $n^{H-1}$ order of the upper bound on the reciprocal worst-case capacity ratio. The exact worst-case ratio of causal to individual capacity remains open for $n,H\ge 3$.

## Theorem 5: capacity gap under deletion (proof route)

Let $E$ contain $k\ge 2$ retained paths. Let $A>0$ be the smallest capacity obtained by removing one path from $E$, and let $G=A-Q_E$. Theorem 5 bounds the relative capacity gap $G/A$. Use the deletion policies at the common bid $A$ (Section VI-A). At shared histories all deletion policies still serve the request; on path $i$'s private suffix, only the policy omitting $i$ can fall short. The weights account for that missing share, and Section II repairs the mixture. With no charging, the initial stocks can serve each private suffix at $A$. An extra policy that idles at shared histories tightens the upper bound on $G/A$ from $1/k$ to $1/(k+1)$.

## Theorem 6: the heterogeneous two-block test (proof route)

In Section VI-B, first check that block one can supply $uq$. Then organize the remaining stocks around the per-battery thresholds $e_j$: shifting stock from above one threshold to below another cannot hurt any continuation. If total residual stock is below the combined threshold, each continuation loses the same amount from its threshold baseline $c_i$. If there is surplus, alternative $i$ needs at least $(a_iq-c_i)_+$ on its high-limit battery and can use at most $d_i$ extra. The subset test sums positive deficits, or takes the largest term when none is positive. No subset enumeration is needed for this fixed-bid test.

## Theorem 7: parity witnesses for two-period integer commands

Use the two-period discharge-only model with full disclosure between periods (Section VI-C). All quantities in this section are integer command quanta. An inclusion-minimal rejection core is infeasible as a whole but feasible after any one path is removed. The maximum core sizes for $n=2,3,4,5,6$ are $2,3,6,10,20$, respectively.

### First actions and subset inequalities

Write $b_j$ for usable stock and $p_j$ for the smaller of the first discharge limit and $b_j$, both expressed in whole quanta. Let $g$ and $t_s$ be the smallest admissible integer dispatch totals in the first and terminal periods. An interval with no admissible integer or a path infeasible by itself gives a singleton rejection. Otherwise we can trim any feasible first action to exactly $g$, decreasing its coordinates without increasing any, which leaves at least as much stock for every continuation. A common first vector thus lies in the finite set

$$
\mathcal X=\{x\in\mathbb Z^n:0\le x_j\le p_j,\ \textstyle\sum_j x_j=g\}.
$$

On path $s$, with terminal limits $D_{sj}$, the maximum terminal output equals $\sum_j\min(b_j-x_j,D_{sj})$. When this is at least $t_s$, the terminal command can be trimmed to $t_s$ in integer units. The minimum expression is $\min_{S\subseteq[n]}\{b(S)-x(S)+D_s(S^c)\}$, because the minimizing subset chooses the smaller term independently for each coordinate. Here $x(S)$, $b(S)$, and $D_s(S)$ denote sums over $S$. Consequently the path is equivalent to **all** the upper rows $x(S)\le b(S)+D_s(S^c)-t_s$.

For a nonsingleton core, distinct single-path deletions require distinct witnesses in $\mathcal X$. If two used the same first vector, it could accommodate the union of the two retained families, which is the whole core: terminal disclosure allows a separate terminal action on each path. Counting $\mathcal X$ gives the coefficient of $z^g$ in $\prod_j(1+z+\cdots+z^{p_j})$. The following argument exploits the subset-row structure for a bound independent of the first limits.

### Extract witnesses that violate a single row by one

From the rows of a core retain an inclusion-minimal infeasible row family, with the box and total fixed. Each core path contributes at least one retained row; otherwise deleting that path would not remove any row needed for the contradiction. Write the row family as $x(S_i)\le c_i$. For each $i$, minimality gives $w^i\in\mathcal X$ satisfying the original rows other than $i$. If an integer relaxation $c'\ge c$ is still infeasible, necessarily $c'_i\le w^i(S_i)-1$. Otherwise $w^i$ would meet all relaxed bounds. Select a maximal infeasible integer right-hand side vector within this finite box, which is nonempty because it contains $c$. Increasing its coordinate $i$ by one makes the system feasible, either by maximality or because that increment reaches the witness bound $w^i(S_i)$. Take a resulting solution $x^i$. At the chosen bounds it meets every row other than $i$, and has $x^i(S_i)=c'_i+1$, since otherwise the infeasible system would already have a solution. These are witnesses for the **relaxed rows**, not deletion policies for the original paths.

### The midpoint test limits the parity graph

Label each witness by its vector of coordinate parities. These labels all have the same total parity, because the first total is $g$. For two witnesses $i,j$, their midpoint meets all common rows. Each exceptional row $i$ or $j$ exceeds its bound by at most $1/2$. If the labels coincide, the midpoint is integer. Its exceptional row sums are then integers at most the corresponding integer bounds plus $1/2$, so it is feasible, a contradiction. All labels are therefore distinct.

If the labels differ in exactly two coordinates $r,s$, only those midpoint coordinates are half-integers. There are two integer roundings preserving the first total: add or subtract $(e_r-e_s)/2$. They stay in the integer box, since the two affected coordinates round to their adjacent integers. A common row rises by at most $1/2$ and ends at an integer, so it still passes. Each exceptional row can block at most one rounding: to violate its integer bound it must increase, which requires that it contain the bit being rounded up but not the bit being rounded down. The two roundings must both be blocked, so each exceptional row separates the two coordinates and their blocking directions are opposite.

### Count labels, including the six-coordinate case

Restrict the labels to any face with $d$ free coordinates; their free-coordinate parity is common. Let $M$ be the number of witnesses in the face and $D_i$ the number of other witnesses there at Hamming distance two from $i$. By the midpoint test, each such neighbor flips one free bit inside $S_i$ and one outside. If $a$ of the free coordinates belong to $S_i$ there are at most $a(d-a)\le\lfloor d^2/4\rfloor$ such flips.

For each of the $2^{d-1}$ opposite-parity labels $v$ in the face, let $a_v$ count the witness labels at distance one. There are $d$ incidences per witness, hence $\sum_v a_v=dM$. In $\sum_v a_v^2$ an ordered pair of equal labels contributes $d$, a pair at distance two contributes $2$ (the two possible intermediate labels), and all other pairs contribute zero. This is the one-flip double count credited in the paper to [Johnson and Talbot](https://doi.org/10.1016/j.jcta.2009.07.004). By Cauchy–Schwarz,

$$
\frac{(dM)^2}{2^{d-1}}\le \sum_v a_v^2=dM+2\sum_i D_i\le M(d+2\lfloor d^2/4\rfloor).
$$

If $M>0$, divide by $M$ and round down to obtain $M\le\lfloor 2^{d-1}(d+2\lfloor d^2/4\rfloor)/d^2\rfloor$. For $d=2,3,4,5$ this gives $2,3,6,10$. For six coordinates, the direct count gives only $21$. To obtain the tighter bound, split on the value of one bit. In each of the two five-dimensional faces, the surviving labels retain the midpoint property and have common free-coordinate parity. Their parity classes need not be the same across faces. Each face contains at most $10$ labels, for a total of at most $20$. The number of paths is no larger than the number of retained rows, hence no larger than these bounds.

### A matching construction

For positive integers $p_j,f_j$, take $b_j=p_j+f_j$ and let $m=\lfloor n/2\rfloor$. The paths are all $m$-subsets. The terminal limit is $f_j+1$ on the named devices and $f_j$ elsewhere. Require $\sum_j(p_j-1)+m$ in the first period and $\sum_j f_j+1$ in the second; both requests may be exact. At least $m$ devices must attain their first limits, since with fewer than $m$ the first total is too small. A path naming $m$ such devices has no extra tick available and fails. For a deletion of $S_0$, choose the first limits on $S_0$ and one below them elsewhere. That schedule meets the first total. Every retained subset contains at least one device outside $S_0$, so its terminal maximum has at least one extra tick and the target is feasible. Thus the full family is a core of size $\binom{n}{m}$, attaining the five bounds.

The ZIP checks `base/proof/check_T7_exact.py` and `supplement/check_parity_count.py` address the finite witnesses and the count, respectively. The witness-to-label reduction is the analytic argument above.

In the extracted ZIP, find `t7_exact` under §VI-C in `audit_map.md`. From the ZIP root, run:

```sh
python -I -S -B -X utf8 base/proof/check_T7_exact.py
python -I -S -B -X utf8 supplement/check_parity_count.py
```

The first command checks 98 first vectors, 41 single deletions, and 508 retained-path witnesses. The second is a separate counting check, not a separate `audit_map.md` entry.

**Dispatch implication.** The shared first dispatch must lie on the device command grid and admit a continuation on every retained path. A continuous feasibility check alone cannot certify an implementable integer command.

## Theorem 8: a one-tick deletion effect at a fixed first total

This section uses the symmetric model in Section VI-D of the paper, with two discharge-only periods and integer commands. There are $n$ batteries, each with stock $2J$ and first-period limit $J$. The first command $x$ is shared by all paths and has the fixed total $g$. At the second period, the subset $S$ of $m$ batteries with high limit $2J$ is revealed; every other battery has limit $J$. The library contains every $m$-subset and $2\le m\le n-2$. Put $\ell=n-m$ and write $nJ-g=nL+r$ with $0\le r<n$.

**Reduction to a subset sum.** Set $z_i=J-x_i$. Then $0\le z_i\le J$, $\sum_i z_i=nL+r$, and the terminal stock is $J+z_i$. A low-limit battery can supply $J$; a high-limit battery can supply $J+z_i$. Therefore the maximum on path $S$ is $nJ+z(S)$, where $z(S)=\sum_{i\in S}z_i$. Every integer total between zero and that maximum is attainable by trimming the discharges. The choice of $z$ is common to all paths, but the terminal discharges may depend on $S$.

**Full library.** Sort the entries of $z$ increasingly. The minimum subset sum $R=z_1+\cdots+z_m$ consists of the smallest $m$ entries. If $R>mL$, integrality forces $z_m\ge L+1$, so the remaining $\ell$ entries consume at least $\ell(L+1)$ of the total. Hence $R\le mL+r-\ell$. Including the case $R\le mL$ gives $R\le mL+[r-\ell]_+$, with $[a]_+=\max(a,0)$. Taking $r$ entries at $L+1$ and the others at $L$ attains the bound. If $r>0$, $L<J$, so this assignment respects the upper cap. The full-library guarantee is $T=nJ+mL+[r-\ell]_+$.

**Omitting one path.** Fix the omitted path $S_0$. Suppose an assignment gives at least $nJ+mL+e$ on every retained path, where $e\ge1$ is an integer. Relabel in sorted order and set $P=\sum_{i<m}z_i$ and $v=z_{m+1}$. Of the two subsets consisting of the first $m-1$ indices plus index $m$ or $m+1$, at least one survives. Their larger sum is $P+v$, so $P+v\ge mL+e$. As $P+v\le mv$, $v\ge L+1$. Also $z_m\ge P/(m-1)$ and the last $\ell$ entries are at least $v$. Using $\ell\ge m/(m-1)$ gives

$$
\begin{aligned}
nL+r &\ge \frac{m}{m-1}P+\ell v\\
&\ge \frac{m}{m-1}(mL+e-v)+\ell v\\
&\ge nL+\ell+\frac{m(e-1)}{m-1}.
\end{aligned}
$$

Thus $r\ge\ell$. For $e\ge2$, the last fraction is strictly larger than $e-1$, so integrality gives $r\ge\ell+e$. If $r<\ell$, no improvement is possible. If $r>\ell$, any improvement would require $e\ge r-\ell+1\ge2$, which violates the bound. At $r=\ell$, only $e=1$ can improve the full-library value. Assign $L$ on $S_0$ and $L+1$ off $S_0$. This fits the caps and has the specified total. Every retained subset uses at least one coordinate outside $S_0$, so it attains at least $nJ+mL+1$. This proves the exact gain of one at $r=\ell$, and zero otherwise. In particular the endpoints $g=0$ and $g=nJ$ have $r=0$ and no gain.

**Worked example.** With $n=4$, $m=2$, $J=2$ and $g=2$, the extra stock totals $6=4\cdot1+2$, so $r=\ell=2$. The full guarantee is $10$ ticks. If the pair $\{1,2\}$ is omitted, use $z=(1,1,2,2)$, or $x=(1,1,0,0)$. Every retained pair has extra sum at least $3$. Thus the guarantee becomes $11$; permuting the coordinates handles any omitted pair.

**Dispatch implication.** At the same first-period total and command resolution, omitting one availability pattern overstates the terminal guarantee by exactly one tick when $r=\ell$ and by zero otherwise.

This is a terminal guarantee at **fixed** $g$, not a general offer-capacity formula. The plant example following Theorem 8 imposes its own tracking band and also optimizes over $g$. In the release ZIP, the row for Section VI-D in `audit_map.md` points to `extra/check_bounded.py` for the finite checks.

For the §VI-D entry `integer_plant_bounded` (including the command decisions in Fig. 1(a)), run from the extracted ZIP root:

```sh
python -I -S -B -X utf8 extra/check_bounded.py
```

## Redispatch or reassess the offer? (Section VII-C)

If a proposed first dispatch fails on the full library, the operator can keep the offer fixed and reoptimize the allocation across batteries. In the primary synthetic experiment (Table I, 25 kW bid grid), fast-forward selection retained 24 of 96 paths per library. Its first dispatch failed the full-library check in 50 of 108 cases. Reallocation at the original offer restored feasibility in 31 of those 50 cases. In the remaining 19, no dispatch policy respecting the observation histories could deliver the offer on the full library.

In seven of these 19 cases, every pair of paths admitted the original offer even though the full library rejected it. On the 25 kW bid grid, the highest feasible full-library offer was one step below the original offer in five of the seven cases and two steps below it in the other two.

Pairwise checks allow different first dispatches for different pairs. The operator must choose one first dispatch for the entire library. A rejection core identifies paths whose requirements make that choice impossible at the proposed offer. To certify the highest feasible grid offer, a feasible policy at that level and a rejection of the next level suffice.

[![Three panels: why pairwise feasibility can fail, outcomes of the 108-library synthetic replay, and the six-versus-nine-path example](vpp-reserve-decision-guide-paths.png)](vpp-reserve-decision-guide-paths.png)

[Open the vector PDF](vpp-reserve-decision-guide-paths.pdf)

**When to redispatch and when to reassess the offer.** (A) Theorem 5’s three-battery example at $q=1$ shows why feasible first dispatches for each pair of paths need not yield one dispatch that works for all three. (B) The Section VII-C fast-forward selection experiment uses 108 synthetic libraries. The heatmap groups the 19 infeasible offers by the fewest paths needed to reject them and the cut needed to reach the highest feasible 25 kW grid offer. The orange connector marks the illustrated 3,925 kW offer: paths 12, 46, and 60 reject it, although every pair passes; the highest feasible grid offer is 3,900 kW. (C) In a separate 20-battery, discharge-only case, six paths reject 1,800 kW. The exact continuous ceiling is about 1,799.751 kW; the nine paths that preserve it include the original six plus the three shown in orange. The grid cuts are not measured delivery shortfalls.

*Image credit:* M5BAT photograph, cropped from [Koltermann et al., RWTH Aachen University dataset report, p. 2](https://publications.rwth-aachen.de/record/985923/files/Report_04-2023.pdf#page=2). The report states a CC BY 4.0 license for the dataset; separate reuse terms for this photograph were not identified. The photograph shows operating context, not the modeled three-battery example or an input to the 108 libraries. The dispatch console is an illustration, not a real system screenshot.

The seven-case breakdown summarizes the original synthetic panel. It measures changes in offer levels, not observed delivery shortfalls. For Table I, see `r54_frozen` in `audit_map.md`. To reproduce the breakdown, match the `ffs` rows at `lot_kw=25` in `terminal_gap_audit.csv` (inside `base/historical/R54_scale_review.zip`) to `base/historical/R56_core/core_results.csv` by fleet size, seed, family and original offer. Select `failing_pairs=0` and round `full_cap_kw` down to the nearest 25 kW.

### A small capacity gap can change the offer step

A separate two-period, discharge-only replay in Section VII-C illustrates the evidence needed for three decisions. In a 20-battery library, six paths suffice to reject 1,800 kW. Those six paths, together with a full-library dispatch at 1,775 kW, establish the highest feasible offer on the 25 kW grid. Preserving the exact continuous capacity requires nine paths. The continuous ceiling is $17367599/9650$ kW, only 0.249 kW (about 0.014%) below the original offer. Crossing the grid threshold changes the offer by one step without implying a 25 kW physical shortfall. The released ZIP verifies this synthetic case with `extra/sixnine/check_sixnine.py`.

### What the timing comparison measures

Across the 96-path libraries in Table I, the full-tree solve took 156 ms at the median and 380 ms at the 95th percentile. Repair with full scans took 57 and 376 ms, respectively. The lower median for repair did not translate into a comparable reduction at the 95th percentile. These timings measure dispatch workflows. They provide no estimate of the cost of extracting or independently verifying a certificate. The experiments concern aggregate delivery. They do not establish feeder feasibility or reductions in delivery failures at operating sites.
