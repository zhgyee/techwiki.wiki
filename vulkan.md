#Semaphores
	submit queue with present presentComplete-semaphores, while window present system, 
	the presentComplete-semaphores signaled, next round fpAcquireNextImageKHR wait for presentComplete-semaphore will return.
```
	VkSemaphoreCreateInfo semaphoreCreateInfo = {};
	semaphoreCreateInfo.sType = VK_STRUCTURE_TYPE_SEMAPHORE_CREATE_INFO;
	semaphoreCreateInfo.pNext = NULL;

	// This semaphore ensures that the image is complete
	// before starting to submit again
	VK_CHECK_RESULT(vkCreateSemaphore(device, &semaphoreCreateInfo, nullptr, &semaphores.presentComplete));

	// This semaphore ensures that all commands submitted
	// have been finished before submitting the image to the queue
	VK_CHECK_RESULT(vkCreateSemaphore(device, &semaphoreCreateInfo, nullptr, &semaphores.renderComplete));

	// The wait semaphore ensures that the image is presented 
	// before we start submitting command buffers agein
	submitInfo.waitSemaphoreCount = 1;
	submitInfo.pWaitSemaphores = &semaphores.presentComplete;


	// The signal semaphore is used during queue presentation
	// to ensure that the image is not rendered before all
	// commands have been submitted
	submitInfo.signalSemaphoreCount = 1;
	submitInfo.pSignalSemaphores = &semaphores.renderComplete;

	fpAcquireNextImageKHR(device, swapChain, UINT64_MAX, presentComplete, (VkFence)nullptr, currentBuffer);

	// Present the current image to the queue
	VkPresentInfoKHR presentInfo = {};
	presentInfo.sType = VK_STRUCTURE_TYPE_PRESENT_INFO_KHR;
	presentInfo.pNext = NULL;
	presentInfo.swapchainCount = 1;
	presentInfo.pSwapchains = &swapChain;
	presentInfo.pImageIndices = &currentBuffer;
	presentInfo.pWaitSemaphores = &renderComplete;
	presentInfo.waitSemaphoreCount = 1;
	
	fpQueuePresentKHR(queue, &presentInfo);	
```