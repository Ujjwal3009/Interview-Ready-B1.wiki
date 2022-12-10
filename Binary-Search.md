https://ide.geeksforgeeks.org/e6241938-f587-42f6-b1a5-3f03532b0461


Aggressive cows 
`java

public class AggressiveCows 
{ 
   boolean isPossible(ArrayList<Integer> stalls,int k,int mid)
   {
       int cowCount=1;
       int lastpos = stalls.get(0);
       for(int i=0;i<stalls.size();i++)
       {
           if(stalls.get(i)-lastpos>=mid)
           {
               cowCount++;
           if(cowCount == k)
           {
               return true;
           }
               lastpos=stalls.get(i);
           }
       }
       return false;
   }
   int aggressive(ArrayList<Integer> stalls,int k)
   {
       Collections.sort(stalls);
       int s=0; 
       int maxi=-1;
       for(int i=0;i<stalls.size();i++)
       {
           maxi= max(maxi, stalls.get(i));
       }
       int e=maxi;
       int ans=-1;
       int mid=s+ (e-s)/2;
       while(s<=e)
       {
           
           if(isPossible(stalls,k,mid))
           {
               ans=mid;
               s=mid+1;
           }
           else
           {
               e=mid-1;
           }
           mid=s+(e-s)/2; 
          }
       return ans;
   }
 
///////////////////`