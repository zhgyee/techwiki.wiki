#architectrue


#SwapChain
Presentation-->SwapChain--->Surface
                   |------->VkImage
#Pipeline State Objects

#RenderPass--The framebuffer env

#Synchronization
* Fences, being used to communicate completion of execution of command buffer submissions to queues back to the application.
* Semaphores, being generally associated with resources or groups of resources and can be used to marshal ownership of shared data. Their status is not visible to the host.
* Events, providing a finer-grained synchronization primitive which can be signaled at command level granularity by both device and host, and can be waited upon by either. Events represent a fine-grained synchronization primitive that can be used to gauge progress through a sequence of commands executed on a queue by Vulkan.
* Barriers, providing execution and memory synchronization between sets of commands.

#vkQueueWaitIdle 
vkQueueWaitIdle is equivalent to submitting a fence to a queue and waiting with an infinite timeout for that fence to signal.    To wait on the host for the completion of outstanding queue operations for a given queue using vkQueueWaitIdle 