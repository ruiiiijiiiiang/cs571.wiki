    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID) {
        NLPNode ancestor, curr = nodes[predicateID];
        List<NLPNode> list = curr.getSubNodeList();
        ancestor = curr.getDependencyHead();
        while (ancestor != null){
            for (NLPNode candidate: head.getDependentList()) {
                if(candidate.getID() != predicateID) {
                    list.add(candidate);
                }
            }
            curr = ancestor;
            ancestor = curr.getDependencyHead();
        }
        return list;
    }