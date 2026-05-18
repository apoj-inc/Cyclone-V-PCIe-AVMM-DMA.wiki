== DMA buffer allocation

To successfully perform DMA transfers, a DMA buffer needs to be allocated in such a way, that both CPU and a peripheral can access it. There are two types of buffer allocation:

* Contiguous - allocates a single physically contiguous DMA buffer;
* Scatter-gather (S/G) - allocates multiple DMA buffers, which are not contiguous between each other. Generally, a single S/G buffer is smaller in size than a single contiguous DMA buffer;

First one is optimized in terms of DMA hardware, because DMA controller needs to keep track of a single address - an address of a single allocated buffer. Second one is optimized in terms of software: systems with MMU make it difficult to find a big contiguous free chunk of memory in physical address space. However, if IOMMU is on board, S/G allocation may not be needed, because allocating a contiguous memory chunk in an IOMMU address space doesn't need the respective physical memory space to be contiguous.

Regardless of DMA buffer allocation type, the task, that comes along with allocating a buffer, is determining, which address should the peripheral use to read/write to the DMA buffer.

== Address space mapping

image::https://github.com/user-attachments/assets/c952d95d-438a-4ee0-bed8-02ab20404961[Memory mapping between address spaces]