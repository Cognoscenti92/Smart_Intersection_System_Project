# Smart_Intersection_System
### Central Controller Operation: Basic Details

Suppose that at a given time $(t = 0)$, the `NS_light` just turned green and the pedestrian lights for the north–south road are also green whereas the `EW_light` is red. We model this green state using two states: `green_1` and `green_2`. The `NS_Light` always transitions to `green_1` and stays in that state for **15 seconds** regardless of the number of cars in `EW_queue`, using the invariant $(t \le 15)$.

Now, depending on whether there are any cars left in the `NS_queue` at the end of 15 seconds, we either transition into `green_2` if there are more cars left in the `NS_queue`, or otherwise into `yellow_1`. If it is in `green_2`, the invariant `isNS_queueEmpty() || t < 60s` throws the light out of this state once the queue is empty or $(t \ge 60)$.

If it is in the `yellow_1` state, it is immediately sent to the `bufferRed` state (where it waits for **3 seconds**) if `isNS_queueEmpty()` was true. If it is false, then there must be a car in transit so we move to `yellow_2`, where we wait for an additional **three seconds** (using the invariant $(t \le 3s)$ ) for the transit car to cross the intersection. Thereafter, we enter the `bufferRed` state and wait **three seconds**.

At the moment when `NS_light` exits the `bufferRed` state and enters the red state, the `EW_light` gets notified using the channel `isNS_Red` and transitions to `green_1`. The same process described in the preceding paragraph repeats. When `EW_light` transitions from the `bufferRed` state to the red state, `NS_light` gets notified using the channel `isEW_Red`.
## Queries for Verification

Several of the following universal safety properties gave rise to a **state space explosion**; the number of reachable states grew beyond what our machine (and UPPAAL’s exhaustive engine) could handle within acceptable time/memory limits. Regardless, the formalized properties in **Linear Temporal Logic (LTL)** are stated as follows.

### 1. Safety Properties

#### a. East–West and North–South lights are never green simultaneously

```
A[] not (is_NS_Green && is_EW_Green)
```

#### b. Pedestrian light for one direction and the traffic light for its perpendicular direction are never green simultaneously

```
A[] not ((pedconNS.NS_Ped_Green && is_EW_Green) ||
         (pedconEW.EW_Ped_Green && is_NS_Green))
```

---

### 2. Liveness Properties

#### a. Ensuring no deadlock

```
A[] not deadlock
```

#### b. All vehicles are eventually allowed to cross

```
A[] (CarGenNS.Wait --> <> CarGenNS.Cross) &&
    (CarGenEW.Wait --> <> CarGenEW.Cross)
```

#### c. All pedestrians are eventually allowed to cross

```
A[] (pedGenNS.Wait --> <> pedGenNS.Cross) &&
    (pedGenEW.Wait --> <> pedGenEW.Cross)
```

#### d. Immediate Property 1

There exists a sequence of events where vehicle and pedestrian greens are interrupted by emergency preemption.

```
E<> ((is_EW_Green && emergency_detect_NS) && <> is_NS_Green) &&
    ((is_NS_Green && emergency_detect_EW) && <> is_EW_Green)
```

#### e. Immediate Property 2

Emergency vehicles receive green within **5 seconds** (since any vehicle/pedestrian crossing the road must finish crossing before the light for the emergency vehicle turns green).

```
A[] (emergency_detect_NS --> <> (is_NS_Green && G - ??? <= 5))
```

The triple question mark (`???`) indicates the existence of an **external observer** performing the required verification.