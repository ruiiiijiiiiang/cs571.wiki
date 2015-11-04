    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
    {
        NLPNode head, curr = nodes[predicateID];
        List<NLPNode> list = new ArrayList<>();
        list.addAll(curr.getSubNodeList());
        head = curr.getDependencyHead();
        while (head != null){
            for (NLPNode node : head.getDependentList()) {
                if(node.getID() != predicateID)
                    list.add(node);
            }
            curr = head;
            head = curr.getDependencyHead();
        }
        return list;
    }