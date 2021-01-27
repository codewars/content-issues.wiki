Rust 1.49 was added, but the following kata are not compatible. Please help updating them.

This is most likely because `rand` changed `gen_range(a, b)` to `gen_range(a..b)`.

---

[BECOME IMMORTAL](https://www.codewars.com/kata/59568be9cc15b57637000054/rust) diff (because kata revision is useless). It was failing because of using moved `rng`. Changed to collect values to Vec instead:

```diff
-        let rng = rand::thread_rng();
-        let mut mn_dist = Uniform::from(1 << mn_range.start()..1 << (mn_range.end() - 1)).sample_iter(rng);
-        let mut l_dist = Uniform::from(l_range).sample_iter(rng);
-        let mut t_dist = Uniform::from(1 << t_range.start()..1 << (t_range.end() - 1)).sample_iter(rng);
+        let mut rng = rand::thread_rng();
+        let mn_dist = (&mut rng).sample_iter(Uniform::from(1 << mn_range.start()..1 << (mn_range.end() - 1))).take(2*nb_tests).collect::<Vec<_>>();
+        let l_dist = (&mut rng).sample_iter(Uniform::from(l_range)).take(nb_tests).collect::<Vec<_>>();
+        let t_dist = (&mut rng).sample_iter(Uniform::from(1 << t_range.start()..1 << (t_range.end() - 1))).take(nb_tests).collect::<Vec<_>>();
         let mut passed = 0;
         it! { { "{}", admonition } =>
-            for _ in 0..nb_tests {
-                let m = mn_dist.next().unwrap();
-                let n = mn_dist.next().unwrap();
-                let l = l_dist.next().unwrap();
-                let t = t_dist.next().unwrap();
+            for i in 0..nb_tests {
+                let m = mn_dist[2*i];
+                let n = mn_dist[2*i + 1];
+                let l = l_dist[i];
+                let t = t_dist[i];
```