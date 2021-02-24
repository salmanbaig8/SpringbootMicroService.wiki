https://github.com/OpenFeign/feign/issues/1018

@GetMapping("/{userId}")
	public List<OrderResponse> getOrdersByUserId(@PathVariable("userId")  String userId);
	
	@GetMapping("/byparam")
	public List<OrderResponse> getAllByReqParam(@RequestParam("userId") String userId);
	
	@PostMapping("/byparam")
	public List<OrderResponse> getAllByPostReqParam(@RequestParam("userId") String userId);
	
	@PostMapping("/{userId}")
	public List<OrderResponse> getAllByPostReqBody(@PathVariable("userId") String userId, @RequestBody OrderResponse order);
