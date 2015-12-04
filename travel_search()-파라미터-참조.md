@Controller
public class SearchController {
	@RequestMapping("travel_search.tvl")
	public String travel_search(SearchVO vo, Model model){
		//System.out.println(searchText);
//		System.out.println(map.size());
		String searchText=vo.getSearchText();
		Map map=new HashMap();
		map.put("searchText", searchText);
		System.out.println(searchText);
		model.addAttribute("vo", vo);
		return "main";
	}
}
