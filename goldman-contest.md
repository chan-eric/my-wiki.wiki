static int traderProfit(int k, int n, int[] A) {
    	
    	if (k==0 || A==null || A.length==0) {
    		return 0;
    	}
    	
    	List<Integer> list = IntStream.of(A).boxed().collect(Collectors.toList());
    	
    	List<Integer> filteredList = filter(list);
    	
    	
    	
    	if (k==1) {
    		
    		
    		
    		//largest in A - smallest A to the left of largest in A
    		//or smallest in A - largest in A to the left of smallest of A
    		//take the max of the two
    	}
    	
    	if (k == 2) {
    		
    	}
    	
    	return 0;
    }
    
    static List<Integer> filter(List<Integer> list) {
    	List<Integer> result = new ArrayList<>();
    	
    	while (list.size() > 0) {
    		int min = nextMin(list);
    		if (min < Integer.MAX_VALUE) {
    			result.add(min);
    		}
    		
    		int max = nextMax(list); 
    		if (max > Integer.MIN_VALUE) {
    			result.add(max);
    		}
    	}

    	return result ;
    }
    
    static int nextMin(List<Integer> list) {
    	int min = Integer.MAX_VALUE;
    	
    	if (list == null || list.size()==0) return min;
    	
    	int i=0;
    	while (i<list.size()) {
    		if (list.get(i) < min) {
    			boolean lowToHigh = i+1<list.size() && list.get(i+1) > list.get(i);
    			
    			min = list.remove(i);
    			
    			if (lowToHigh) break;
    		} else {
    			i++;
    		}
    	}
    	return min;
    }
    
    static int nextMax(List<Integer> list) {
    	int max = Integer.MIN_VALUE;
    	
    	if (list == null || list.size()==0) return max;
    	
    	int i = 0;
    	
    	while (i<list.size()) {
    		if (list.get(i) > max) {
    			boolean highToLow = i+1<list.size() && list.get(i+1) < list.get(i);
    			
    			max = list.remove(i);
    			
    			if (highToLow) break;
    		} else {
    			i++;
    		}
    	}
    	
    	return max;
    }