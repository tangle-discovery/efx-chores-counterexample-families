# naive.cpp

Decider 3: every assignment of individual chores, literal definition; tiny instances only, used to test the other two.

```cpp
// Literal-definition brute force: enumerate ALL n^m assignments of individual chores to individual agents
// and test EFX straight from the definition. Only for tiny instances; used to test the two fast deciders.
// Input format as efx_dfs.cpp (types/kinds are expanded to individual agents and chores).
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
int main(){
  int T,K; if(scanf("%d %d",&T,&K)!=2) return 1;
  vector<int> cnt(T),cop(K); for(auto&x:cnt) scanf("%d",&x); for(auto&x:cop) scanf("%d",&x);
  vector<vector<ll>> cost(T,vector<ll>(K)); for(auto&r:cost) for(auto&x:r) scanf("%lld",&x);
  vector<int> at; for(int t=0;t<T;t++) for(int j=0;j<cnt[t];j++) at.push_back(t);
  vector<int> ck; for(int k=0;k<K;k++) for(int j=0;j<cop[k];j++) ck.push_back(k);
  int n=at.size(), m=ck.size();
  vector<vector<ll>> c(n,vector<ll>(m)); for(int i=0;i<n;i++) for(int g=0;g<m;g++) c[i][g]=cost[at[i]][ck[g]];
  vector<int> owner(m,0); ll total=0, efx=0; vector<int> first;
  while(true){
    total++;
    // cost of each bundle to each agent, and each agent's cheapest own chore
    static ll val[16][16]; static ll mn[16]; 
    for(int i=0;i<n;i++){ mn[i]=LLONG_MAX; for(int j=0;j<n;j++) val[i][j]=0; }
    for(int g=0;g<m;g++){ int o=owner[g]; for(int i=0;i<n;i++) val[i][o]+=c[i][g]; if(c[o][g]<mn[o]) mn[o]=c[o][g]; }
    bool ok=true;
    for(int i=0;i<n&&ok;i++){ if(mn[i]==LLONG_MAX) continue; // empty bundle: nothing to check
      // removing the cheapest chore is the binding case of "for every chore g in X_i"
      ll t=val[i][i]-mn[i]; for(int j=0;j<n;j++) if(j!=i && t>val[i][j]){ok=false;break;} }
    if(ok){ efx++; if(first.empty()) first=owner; }
    int g=0; while(g<m){ if(++owner[g]<n) break; owner[g]=0; g++; }
    if(g==m) break;
  }
  printf("n=%d m=%d %s assignments=%lld efx_assignments=%lld\n",n,m,efx?"EFX EXISTS":"NO EFX",total,efx);
  return 0;
}
```
