Welcome to the MSImageChangeSizeWithScroll wiki! -- write by Misheral.

- (void)scrollViewDidScroll:(UIScrollView *)scrollView{
    CGPoint point = scrollView.contentOffset;
    CGFloat offsetY = point.y;
    CGRect rect = self.headerView.frame;
    if (offsetY <= 0) {
        offsetY = offsetY < -kTableHeaderImageHeight ? offsetY : -kTableHeaderImageHeight;
        rect.origin.y = offsetY;
        rect.size.height = -offsetY;
    }
    self.headerView.frame = rect;
}
