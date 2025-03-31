

# Figure 4: Circos plot with circlize in R
This code generates the circos plots of final Hifiasm assemblies HDA149v1.0 (A) and HDA330v1.0 (B) show long terminal repeat content across 1 MB windows in track 1, gap locations in track 2 and telomere repeat peaks across 1 kb windows in track 3.
![](https://www.frontiersin.org/files/Articles/1184112/fpls-14-1184112-HTML/image_m/fpls-14-1184112-g004.jpg)
```{r}
library(ggplot2)
library(dplyr)
library(circlize)

##############
# Chromosomes 
##############

chromosomes<-read.table(file="YakHifi_HDA149_B5_FINAL.fasta.fai", header=F, stringsAsFactors = T, fill = T)
chr<-c("chr1", "chr2", "chr3", "chr4", "chr5", "chr6", "chr7", "chr8", "chr9", "chr10", "chr11", "chr12")
chromosomes <- chromosomes %>% filter(V1 %in% chr)
chromosomes$start <- 0
chromosomes <- chromosomes %>% select(V1, start, V2)
chromosomes

# Reorder in correct chromosome order
refIDsToKeepOrdered = unlist(strsplit(chr, ","))
chromosomes$V1 = factor(chromosomes$V1, levels = refIDsToKeepOrdered) # set order of refID


############
# Gaps
#############
gap <- read.table(file="GAPS_YakHifi_HDA149_B5_FINAL.txt", header=F, stringsAsFactors = F, fill = T)
head(gap)
gap <- gap %>% select(V1, V2, V3)
gap$value <- 0.25

# Reorder in correct chromosome order
refIDsToKeepOrdered = unlist(strsplit(chr, ","))
gap$V1 <- as.factor(gap$V1)
gap$V1 = factor(gap$V1, levels = refIDsToKeepOrdered) # set order of refID

##############
# Telomeres 
###############
telo1 <- read.table(file="YakHifi_HDA149_B5_FINAL_AAAAATAGTAG_telomeric_repeat_windows.tsv", header=T, stringsAsFactors = F, fill = T)
telo2 <- read.table(file="YakHifi_HDA149_B5_FINAL_TTAGG_telomeric_repeat_windows.tsv", header=T, stringsAsFactors = F, fill = T)
head(telo1)

telo <- full_join(telo1, telo2, by=c("id", "window"))
telo <- telo %>% 
  mutate(sum = rowSums(across(c(forward_repeat_number.x, forward_repeat_number.y, reverse_repeat_number.x, reverse_repeat_number.y)), na.rm=TRUE)) %>%
  select(id, window, sum)
colnames(telo)[3]<-"counts"
head(telo)

# Need to make a region file for the telomere counts
# id, start, stop, value

chr_telo <- telo %>% filter(id %in% c("chr1", "chr2", "chr3", "chr4", "chr5", "chr6", "chr7", "chr8", "chr9", "chr10", "chr11", "chr12"))
chr_telo$Threshold<-cut(chr_telo$counts,breaks=c(-Inf,50,Inf),labels=c("grey","color"))

new_telo<-chr_telo %>% select(id, window, counts)
new_telo <- new_telo %>%   group_by(id) %>% mutate(start = lag(window, n=1, order_by=id))
new_telo <- new_telo %>% select(id, start, window, counts) %>% replace(is.na(.), 1)
head(new_telo)

# Reorder in correct chromosome order
refIDsToKeepOrdered = unlist(strsplit(chr, ","))
new_telo$id = factor(new_telo$id, levels = refIDsToKeepOrdered) # set order of refID



############
# LTR
#############

ltr <- read.table(file="nocomments_YakHifi_HDA149_B5_FINAL.fasta.finder.combine.gff3", header=F, stringsAsFactors = F, fill = T)
head(ltr)

ltr <- ltr %>% filter(V3 == "repeat_region") %>% select(V1, V4, V5)
colnames(ltr) <- c("id", "start", "stop")


#### Calculate number of LTR in sliding windows #####

# Get number of 1 Mb windows for each chromosome to use as breaks in hist
chromosomes2 <- data.frame(chromosomes, buckets=ceiling(unlist(chromosomes$V2)/1000000))
# Calculate number of LTR in sliding windows
##### Chr1
ltrt <- ltr %>% filter(id=="chr1")
hist <- hist(ltrt$start,  breaks=chromosomes2[1,4])
stop <- hist$breaks[-1]
counts<- hist$counts
# chr, start, stop, counts
x <- data.frame(stop, counts)
x$id <- "chr1"
x$start <- x$stop - (1000000-1)
# save for later
chr1<-x

##### Chr2
ltrt <- ltr %>% filter(id=="chr2")
hist <- hist(ltrt$start,  breaks=chromosomes2[2,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr2"
x$start <- x$stop - (1000000-1)
chr2<-x

#### Chr3 
ltrt <- ltr %>% filter(id=="chr3")
hist <- hist(ltrt$start,  breaks=chromosomes2[3,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr3"
x$start <- x$stop - (1000000-1)
chr3<-x

#### Chr4 
ltrt <- ltr %>% filter(id=="chr4")
hist <- hist(ltrt$start,  breaks=chromosomes2[4,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr4"
x$start <- x$stop - (1000000-1)
chr4<-x

#### Chr5 
ltrt <- ltr %>% filter(id=="chr5")
hist <- hist(ltrt$start,  breaks=chromosomes2[5,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr5"
x$start <- x$stop - (1000000-1)
chr5<-x

#### Chr6 
ltrt <- ltr %>% filter(id=="chr6")
hist <- hist(ltrt$start,  breaks=chromosomes2[6,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr6"
x$start <- x$stop - (1000000-1)
chr6<-x

#### Chr7 
ltrt <- ltr %>% filter(id=="chr7")
hist <- hist(ltrt$start,  breaks=chromosomes2[7,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr7"
x$start <- x$stop - (1000000-1)
chr7<-x

#### Chr8 
ltrt <- ltr %>% filter(id=="chr8")
hist <- hist(ltrt$start,  breaks=chromosomes2[8,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr8"
x$start <- x$stop - (1000000-1)
chr8<-x

#### Chr9 
ltrt <- ltr %>% filter(id=="chr9")
hist <- hist(ltrt$start,  breaks=chromosomes2[9,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr9"
x$start <- x$stop - (1000000-1)
chr9<-x

#### Chr10 
ltrt <- ltr %>% filter(id=="chr10")
hist <- hist(ltrt$start,  breaks=chromosomes2[10,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr10"
x$start <- x$stop - (1000000-1)
chr10<-x

#### Chr11 
ltrt <- ltr %>% filter(id=="chr11")
hist <- hist(ltrt$start,  breaks=chromosomes2[11,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr11"
x$start <- x$stop - (1000000-1)
chr11<-x

#### Chr12 
ltrt <- ltr %>% filter(id=="chr12")
hist <- hist(ltrt$start,  breaks=chromosomes2[12,4])
stop <- hist$breaks[-1]
counts<- hist$counts
x <- data.frame(stop, counts)
x$id <- "chr12"
x$start <- x$stop - (1000000-1)
chr12<-x

#bind all chr back together
ltr2 <-rbind(chr1, chr2, chr3, chr4, chr5, chr6, chr7, chr8, chr9, chr10, chr11, chr12)
ltr2 <- ltr2 %>% select(id, start, stop, counts)
head(ltr2)


# Reorder in correct chromosome order
refIDsToKeepOrdered = unlist(strsplit(chr, ","))
ltr2$id = factor(ltr2$id, levels = refIDsToKeepOrdered) # set order of refID
str(ltr2)

# Clean up
remove(ltrt, x, chr1, chr2, chr3, chr4, chr5, chr6, chr7, chr8, chr9, chr10, chr11, chr12)


########################
##### Circos plot ######
########################


jpeg("circos_HDA149_v2.jpeg", width = 4, height = 4, units = 'in', res = 600)

# fancy genomes
circos.clear()
col_text <- "grey40"
circos.par("track.height"=0.8, gap.degree=3, cell.padding=c(0, 0, 0, 0))
circos.initialize(sectors=chromosomes$V1, xlim=chromosomes[,2:3])

# genomes
circos.track(ylim=c(0, 1), panel.fun=function(x, y) {
  chr=CELL_META$sector.index
  xlim=CELL_META$xlim
  ylim=CELL_META$ylim
  circos.text(mean(xlim), mean(ylim), chr, cex=0.6, col=col_text, 
              facing="bending.inside", niceFacing=TRUE)
}, bg.col="grey90", bg.border=F, track.height=0.06)

# genomes x axis
brk <- c(0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5)*10^8
circos.track(track.index = get.current.track.index(), panel.fun=function(x, y) {
  circos.axis(h="top", major.at=brk, labels=round(brk/10^6, 1), labels.cex=0.35, 
              col=col_text, labels.col=col_text, lwd=0.5, labels.facing="clockwise")
}, bg.border=F)

# plot LTR windows
circos.genomicTrack(data=ltr2, panel.fun=function(region, value, ...) {
  circos.genomicLines(region, value, type="l", col="#8B0046", lwd=0.6)
}, track.height=0.08, bg.border=F)

# plot gaps
circos.genomicTrack(data=gap, ylim = c(0, .25), panel.fun=function(region, value, ...) {
  circos.genomicLines(region, value, type="h", col="#8B0046", lwd=0.8)
}, track.height=0.04, bg.border=F)

# plot telomeres
circos.genomicTrack(data=new_telo, panel.fun=function(region, value, ...) {
  circos.genomicLines(region, value, type="l", col="#8B0046", lwd=0.6)
}, track.height=0.08, bg.border=F)

#circos.yaxis(at=c(100, 300), labels.cex=0.25, lwd=0, tick.length=0, labels.col=col_text, col="#FFFFFF")
dev.off()

ggsave(paste0("circos_HDA149", ".jpeg"), width = 8, height = 8, units="in", device='jpeg', dpi=600)
```