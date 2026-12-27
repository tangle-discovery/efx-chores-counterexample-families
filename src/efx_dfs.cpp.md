# efx_dfs.cpp

Decider 1: exhaustive depth-first search over bundles (vectors of counts per kind) with pairwise EFX tests.

```cpp
// Exact EFX decider for chores instances given by agent types and chore kinds.
// Input: T K / counts of agents per type (T ints) / copies per kind (K ints) / T rows of K costs
// Optional argv[1]="all" -> count all EFX allocations (up to symmetry), print up to argv[2] of them.
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
int T,K; vector<int> cnt, cop; vector<vector<ll>> cost;
vector<vector<int>> vecs; vector<vector<ll>> C, Tau; // per vec per type
vector<int> agentType; int n;
vector<int> rem; vector<int> chosen;
ll found=0; ll limitPrint=0; bool wantAll=false; ll nodes=0;
vector<ll> maxTau, minC;
void printAlloc(){
  for(int i=0;i<n;i++){ printf("  type%d:(",agentType[i]); for(int k=0;k<K;k++) printf("%d%s",vecs[chosen[i]][k],k+1<K?",":""); printf(")"); }
  printf("\n");
}
bool dfs(int i,int startIdx){
  nodes++;
  if(i==n){
    for(int k=0;k<K;k++) if(rem[k]) return false;
    found++; if(found<=limitPrint) printAlloc();
    return !wantAll;
  }
  int t=agentType[i];
  int V=vecs.size();
  int st = (i>0 && agentType[i-1]==t)? startIdx:0;
  for(int v=st; v<V; v++){
    const vector<int>&w=vecs[v]; bool ok=true;
    for(int k=0;k<K;k++) if(w[k]>rem[k]){ok=false;break;}
    if(!ok) continue;
    if(i==n-1){ for(int k=0;k<K;k++) if(w[k]!=rem[k]){ok=false;break;} if(!ok) continue; }
    for(int u=0;u<T;u++) if(C[v][u]<maxTau[u]){ok=false;break;}
    if(!ok) continue;
    if(Tau[v][t]>minC[t]) continue;
    // self check trivially ok
    vector<ll> sm=maxTau, sc=minC;
    maxTau[t]=max(maxTau[t],Tau[v][t]);
    for(int u=0;u<T;u++) minC[u]=min(minC[u],C[v][u]);
    for(int k=0;k<K;k++) rem[k]-=w[k];
    chosen[i]=v;
    bool r=dfs(i+1,v);
    for(int k=0;k<K;k++) rem[k]+=w[k];
    maxTau=sm; minC=sc;
    if(r) return true;
  }
  return false;
}
int main(int argc,char**argv){
  if(argc>1 && string(argv[1])=="all"){ wantAll=true; limitPrint= argc>2? atoll(argv[2]):20; } else limitPrint=1;
  if(scanf("%d %d",&T,&K)!=2) return 1;
  cnt.resize(T); cop.resize(K); cost.assign(T,vector<ll>(K));
  for(auto&x:cnt) scanf("%d",&x); for(auto&x:cop) scanf("%d",&x);
  for(int t=0;t<T;t++) for(int k=0;k<K;k++){ scanf("%lld",&cost[t][k]); if(cost[t][k]<=0){fprintf(stderr,"nonpositive cost\n");return 2;} }
  n=0; for(int t=0;t<T;t++) for(int j=0;j<cnt[t];j++){ agentType.push_back(t); n++; }
  // enumerate vectors
  vector<int> w(K,0);
  while(true){
    vecs.push_back(w);
    int k=0; while(k<K){ if(w[k]<cop[k]){w[k]++;break;} w[k]=0;k++; }
    if(k==K) break;
  }
  int V=vecs.size(); C.assign(V,vector<ll>(T)); Tau.assign(V,vector<ll>(T));
  for(int v=0;v<V;v++) for(int t=0;t<T;t++){
    ll c=0, mn=LLONG_MAX; for(int k=0;k<K;k++){ c+=vecs[v][k]*cost[t][k]; if(vecs[v][k]>0) mn=min(mn,cost[t][k]); }
    C[v][t]=c; Tau[v][t]= (mn==LLONG_MAX)?0:c-mn;
  }
  rem=cop; chosen.assign(n,0); maxTau.assign(T,0); minC.assign(T,LLONG_MAX);
  dfs(0,0);
  int m=0; for(int x:cop) m+=x;
  if(wantAll) printf("n=%d m=%d EFX allocations (up to same-type symmetry): %lld nodes=%lld\n",n,m,found,nodes);
  else printf("n=%d m=%d %s nodes=%lld\n",n,m,found?"EFX EXISTS":"NO EFX",nodes);
  return 0;
}
```
